## 1/ Remarques générales

**1.1 Gestion du code**

Le projet utilise les mêmes sources versionnées sur un seul dépôt pour 4 sites : 
- prestatimeboutique.fr
- tamtamice.fr
- breizhce.com
- billetterie.horizon-ce.fr

Lors des déploiements sur les preprod/prod il faut donc penser à mettre à jour les 4 sites.

Certains éléments sont "personnalisés" par site. La fonction getenv est utilisée pour récupérer le slug du site 
paramétré dans le .env afin de pouvoir différencier ces éléments par site.

**1.2 Gestion des base de données**

Le projet utilise la même structure pour les 4 sites mais les bases de données sont séparées étant donné que chaque
site possède sa propre base de produits, clients, etc...

Les sites disposent d'une base d'offres mutualisées (produits non achetables) intégrable en iframe (cf. point 3.10).

Le catalogue Reduc CE est commun aux 4 sites, toutefois certains sites peuvent ne pas vendre certains catalogues produits Reduc CE.

**1.3 Gestion des assets**

Chaque site utilise le même template avec des fichiers css, js et img spécifiques dans /assets

- Eviter de modifier les fichiers css du template à cause des problèmes de cache navigateur
- Mettre les overrides css dans le /assets/sass/main.scss
- Le code css de chaque site peut-être modifié dans /assets/template/hoplie/colors/xxxxx.css de même que certains éléments graphiques (favicon, logos, etc...)

**1.4 Google Map**

Chaque site dispose de sa propre clé Google Map, attention à ne pas mélanger les clés car il peut y avoir beaucoup de requêtes de géolocalisation.

## 2/ Reduc CE

Prestataire technique qui sert d'interface entre les 4 sites et les différents fournisseurs de (e)billets.

L'objectif est de mettre en vente les (e)billets de ces fournisseurs en utilisant le webservice développé par Reduc CE.

Principe de fonctionnement :

- Reduc CE dépose quotidiennement sur le FTP de chaque site les flux XML complets des différents catalogues de (e)billets
- Une tâche cron met à jour le catalogue produit Reduc CE dans la base de données de chaque site
- Affichage du catalogue produit Reduc CE sur chaque site
- Réservation des (e)billets sur chaque site
- Génération des (e)billets PDF sur chaque site

**2.1 Mise à jour des flux XML**

Les flux XML sont déposés tous les jours à 4h par Reduc CE dans le dossier suivant (des accès FTP spécifiques ont été créés par SOS Data) :

```
/www/public/import/webservice
```

Les produits Reduc CE sont répartis dans différents catalogues (1 catalogue = 1 flux XML). Certains catalogues ont des règles 
de gestion spécifiques, notamment les ebillets / skipass. Les documentations de l'API sont dans ressources.

**2.1.1 Mise à jour des produits**

Tous les jours à 05h30
```
30 5 * * * /bin/bash /home/breizhceco/scripts/hoplie-webservice-produit.sh > /dev/null 2>&1
```

A cause de la taille du catalogue ebillet (+300Mo) la mise à jour du catalogue s'effectue en deux étapes.

```
cd /home/breizhceco/www && /usr/bin/php7.3 /home/breizhceco/www/bin/console hoplie:webservice:produit;
sleep 300
cd /home/breizhceco/www && /usr/bin/php7.3 /home/breizhceco/www/bin/console hoplie:webservice:produit --fichier=reducticket.fr.xml;
```

Par défaut la commande ignore le flux reducticket.fr.xml qui contient le catalogue ebillets. Si un fichier est passé en paramètre
seul ce fichier est pris en compte par la commande.

Dans le catalogue ebillet 1 séance = 1 produit. Une séance peut avoir plusieurs tarifs et catégories de places disponibles qui sont donc gérés en déclinaison.

Enfin les produits sont géolocalisés soit à partir d'une adresse, soit à partir de coordonnées GPS fournie par Reduc CE.

**2.1.2 Mise à jour des images des produits**

Tous les jours à 06h00
```
0 6 * * * cd /home/breizhceco/www && /usr/bin/php7.3 /home/breizhceco/www/bin/console hoplie:webservice:image > /dev/null 2>&1
```

Cette commande télécharge les images des produits Reduc CE sur le FTP dans le dossier suivant :

```
/www/public/import/webservice/images
```

Les images sont ensuite intégrées dans la base de données avec Sonata Media.

**2.1.3 Mise à jour des catégories de produits**

Tous les jours à 23h00
```
0 23 * * * cd /home/breizhceco/www && /usr/bin/php7.3 /home/breizhceco/www/bin/console hoplie:webservice:categorie > /dev/null 2>&1
```

Si un produit Reduc CE utilise une catégorie non existante ou non mappée en base de données, il sera importé avec la catégorie "Non catégorisé".

Cette commande récupère également des données de géolocalisation chez Reduc CE pour l'import des produits.

---

**2.2 Affichage des flux XML**

L'affichage des produits Reduc CE est identique à celui des produits du site à l'exception des produits du catalogue ticket (ebillets) qui sont liés à une manifestation. 

Exemple de produit avec manifestation :
https://billetterie.horizon-ce.fr/manifestation/patrick-bruel-en-acoustique-25

**2.2.1 Sélection d'une séance (par tarif)**

La manifestation peut avoir plusieurs séances. 

- Chaque séance peut avoir plusieurs catégories de place (ex : assis / debout). 
- Chaque catégorie de place peut avoir plusieurs tarifs (ex : enfant / adulte)

Un tableau récapitule l'ensemble de choix possibles avec un bouton d'ajout pour chaque choix.

Dans ce cas le choix de la place est aléatoire.

**2.2.2 Sélection d'une séance (sur plan)**

Un widget javascript développé par Reduc CE a été intégré pour permettre la sélection des places via un plan interactif.

Dans ce cas le choix de la place est manuel.

---

**2.3 Création d'une commande Reduc CE**

Le code du site repose sur la base ecommerce, mais les éléments spécifiques pour Reduc CE ont été ajoutés progressivement,
malheureusement au détriment de la lisibilité des controllers.

```
/src/Controller/AjaxController.php
/src/Controller/CommandeController.php
/src/EventSubscriber/CommandeSubscriber.php
/src/Manager/WebserviceManager.php
```

Le principe est le suivant :
- Appel à la fonction RESERVATION_PLACE_TICKET_ARRAY (catalogue ticket uniquement), le billet est alors réservé chez Reduc CE pour 20 minutes
- Appel aux fonctions CREATION_COMMANDE_ARRAY et INSERTION_LIGNE_COMMANDE_ARRAY_V3 pour créer la commande chez Reduc CE
- Appel à la fonction COMPLETER_COMMANDE_ARRAY_V3 (retrait en magasin uniquement)
- Appel à la fonction PASSATION_COMMANDE pour valider la commande chez Reduc CE (lorsque la commande passe en statut paiement accepté)

Les commandes de ebillets doivent impérativement être payées par Carte bancaire sans quoi le délai de 20 min avant la passation sera expiré.

**2.4 Génération des e-billets PDF**

Les e-billets au format PDF sont récupérées depuis le webservice Reduc CE via la fonction GET_BILLET.

Ils sont ensuite sauvegardés sur le FTP dans le dossier suivant :
```
/www/public/billet
```

Ils sont accessibles depuis le compte client/backoffice et sont également envoyés par mail au client.

Il arrive parfois que le ebillet ne soit pas immédiatement disponible chez Reduc CE, dans ce cas le client devra les récupérer depuis son compte utilisateur.


## 3/ Utilisation

Se référer à la documentation de la base ecommerce pour les principes généraux. Sont listés ici les différences spécifiques à Tamtam & Co.

**3.1 Produits et attributs**

Les informations spécifiques aux produits Reduc CE sont stockées dans la table produit_reduc_ce.

Deux groupes d'attributs sont spécifiques aux produits Reduc CE :

- Le groupe attribut tarifs est utilisé pour les types de tarifs
- Le groupe attribut places est utilisé pour les catégories de place

L'intégralité des produits de la base de données sont géolocalisés via Google Map à partir des données fournies par Reduc CE (coordonnées GPS ou adresse).

**3.2 Codes barres**

Un import de codes EAN13 et EAN128 est en place pour générer des ebillets PDF.

Lorsqu'un produit possède des codes barres, le client doit renseigner le nom et prénom de chaque ayant droit (1 ayant droit = 1 billet) dans sa commande.

Un système d'alerte de stock est en place sur les ebillets émis par le site. Lors d'un réassort les billets qui étaient manquants sont automatiquement envoyés au client (premier commandé = premier servi).

**3.3 Catégories**

Différent types de catégories sont en place :

- Catégories produits spécifiques au site
- Catégories produits spécifiques à Reduc CE (ces catégories **doivent** être mappées à une catégorie produit du site)
- Catégories actualités spécifiques au site
- Catégories actualités spécifiques aux groupes CSE (leur visibilité est gérée par groupe CSE)
- Catégories d'offres pour les offres mutualisées

**3.4 Utilisateurs et groupes**

Les utilisateurs appartiennent obligatoirement à un groupe CSE (= groupe utilisateur) et ont un rôle spécifique :
- CLIENT
- DELEGUE CE
- MUTUALISE (pour les offres mutualisées uniquement)
- ADMINISTRATEUR

Les utilisateurs avec le rôle DELEGUE CE ont la possibilité d'ajouter des actualités et de gérer diverses informations 
concernant leur groupe CSE (gestion cagnotte CSE, affichage fomulaire de contact sur la page "Mon CSE", etc...)

La page "Mon CSE" (qui peut être activée ou non par groupe CSE) fait office de mini-site personnalisé pour les groupes CSE.

**3.5 Commandes**

La gestion des commandes est identique à celle de la base ecommerce mis à part les interactions avec le webservice Reduc CE (cf. point 2.3).

Les informations relatives à Reduc CE concernant les ayants droits (ebillets) et skieurs (skipass) sont visibles depuis le détail de la commande.

Un système de remboursement (avoir) a été mis en place, toutefois **ce n'est pas** un remboursement via le TPE.

**3.6 Avoirs**

Il faut distinguer 2 types d'avoirs sur le site :
- Avoir pouvant être utilisé en mode de paiement
- Avoir non utilisable en mode de paiement (opération comptable suite à un remboursement depuis le TPE par ex)

C'est l'administrateur qui décide quel type d'avoir il souhaite générer depuis le détail de la commande.

La génération et l'utilisation des avoirs sont historisés dans la table avoir_historique.

**3.7 Transporteur**

En plus des transporteurs spécifiques à chaque site, certains transporteurs en lien avec Reduc CE ont été mis en place selon des règles de gestion spécifiques propres à Reduc CE.

- TRANSPORTEUR_NORMAL_EBILLET (utilisé pour les ebillets)
- TRANSPORTEUR_PREMIUM_EBILLET (utilisé pour les ebillets, prix plus elevé)
- TRANSPORTEUR_RETRAIT_MAGASIN (proposé dès que la commande contient un billet à retirer en magasin)
- TRANSPORTEUR_BILLET_PAPIER (utilisé pour les billets papiers)
- TRANSPORTEUR_SKIPASS (utilisé pour les skipass, prioritaire par rapport au billet papier)
- TRANSPORTEUR_RECOMMANDE (utilisé pour les billets papiers/skipass, prix plus elevé)

Le détail des règles de gestion pour la livraison est dans ce fichier :

```
/src/Manager/LivraisonManager.php
```

**3.8 Subventions**

Le système de subventions est basé sur le moteur de promotions mais a été lourdement modifié.

L'utilisation des subventions est historisée dans les tables promotion_historique et cagnotte_historique en fonction du type de subvention.

L'administrateur peut définir la priorité d'application des subventions (les subventions de type 1 et 2 ne sont pas cumulables) :
https://billetterie.horizon-ce.fr/admin/app/user-usergroup/2/boutique-promotiongrouppriorite/list?filters=reset

**3.8.1 Remise sur l'ensemble d'une catégorie et/ou sur une sélection de produit**

Permet de définir une remise en pourcentage/valeur pour les produits eligibles (Ex : -50% sur les billets aquarium pour le groupe CSE "hoplie" du 01/05/2021 au 31/05/2021, dans la limite de 2 utilisations par mois, plafonnée à 50€ par mois)

- Remise en pourcentage : Pourcentage de remise appliqué sur le prix de vente TTC du produit
- Remise en valeur : Remise en euros appliquée sur le prix de vente TTC du produit
- Plafond par article : Remise maximum accordée si la remise en pourcentage dépasse ce plafond
- Périodicité : Utilisé pour imposer des conditions dans la période sélectionnée
- Nombre d'utilisations maximum dans la période : Permet d'ajouter une condition du type (2 utilisations / mois)
- Nombre d'utilisations maximum par commande : Permet d'ajouter une condition du type (2 utilisations / commande)
- Plafond dans la période : Permet d'ajouter une condition du type (dans la limite de 50€)

Cette subvention s'applique dans les listes de produits dès l'instant que le client est éligible à la subvention.

**3.8.2 Prix fixe payé par le client**

Permet de définir un prix fixe pour les produits eligibles (Ex : billets cinéma à 4€ pour le groupe CSE "hoplie" du 01/05/2021 au 31/05/2021)

- Prix TTC fixe du produit payé par le client : Prix de vente TTC du produit

Les champs identiques au premier scénario fonctionnent de la même manière.

Cette subvention s'applique également dans les listes de produits dès l'instant que le client est éligible à la subvention.

**3.8.3 Subvention cagnotte appliquée sur le panier**

Permet de définir une subvention (annuelle le plus souvent) qui va être utilisée lorsque l'administrateur / délégué CE crédite la cagnotte d'un utilisateur.

Le principe est le suivant :
- L'administrateur créé une subvention cagnotte avec les conditions souhaitées
- L'administrateur / délégué CE crédite cette subvention cagnotte pour un ou plusieurs utilisateurs d'un groupe CSE via ce formulaire https://billetterie.horizon-ce.fr/admin/app/user-usergroup/2/cagnotte
- L'utilisateur choisi de payer ou non une partie/totalité de sa commande avec sa cagnotte (si la commande est eligible)

Comme pour les avoirs, la sélection de la subvention cagnotte s'effectue sur la page de paiement.

**3.9 Modes de paiement**

Chaque site dispose de modes de paiement différents, les identifiants sont stockés dans les .env de chaque site.

- prestatimeboutique.fr : Monetico / chèque / virement
- tamtamice.fr : Monetico / chèque
- breizhce.com : Payline / chèque
- billetterie.horizon-ce.fr : Monetico / chèque / virement

Les modes de paiement chèque/virement sont désactivés pour les retraits en magasin car le client doit renseigner les 4 derniers 
chiffres de sa CB dans le tunnel d'achat pour pouvoir retirer sa commande en magasin. 

Les modes de paiement chèque/virement ne sont pas recommandés pour les ebillets à cause du délai de passation de 20 minutes chez Reduc CE.
Cette problématique a déjà été remontée.

**3.10 Offres mutualisées**

Chaque site dispose d'une base d'offres mutualisées (produits non achetables) intégrable en iframe.
Il est possible de restreindre la visiblité des offres à certains sites uniquement.

Lorsque l'iframe est intégrée, on passe le slug du site en paramètre de l'URL de l'iframe afin d'identifier le site en question, par ex :
https://www.tamtamice.fr/offres?site_name=prestatime&googlekey=AIzaSyAvEGf3M5hmBJH1VxXCuElBDYdCDKIy9G0

Cette base d'offres mutualisées est hébergée **uniquement** sur tamtamice. Chaque site dispose d'un compte utilisateur spécifique pour gérer ces offres (identifiants sur hoplie gestion).
https://www.tamtamice.fr/login
