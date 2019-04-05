Welcome to the dichipot wiki!

# DICHIPOT

*A simple solution to share expenses*

## versions history

### version 0.1 (inprogress)

* First release.
* User authentication and authorisation with AWS Cognito.

### Todo

* gestion des erreurs
  * erreur cognito si pas de connection
  * division par 0 si tous les poids 0
  * filtrer les majuscules dans le mail
  * validation des champs
  * PB update event  (pourquoi faut il mettre à jour le lien user ?)
* finition UI
  * ajout explication dans les formulaires
  * ordre user dans total et dans nouvelle opération
  * édition événement avec pseudos éditables
  * possibilité d’ajout de nouveaux participant
  * changement de mail ? si erreur et email non confirmé
  * espace de séparation avant le cadre total sur xs
  * balance dans les cards évènement
  * champ catégorie ? suppression ?
* procédure de déploiement en mode production
  * composer install --no-dev --optimize-autoloader
  * about
  * indiquer un numéro de version de code sur home page
  * formulaire de contact (voir lien avec github)
* présentation avec screenshot ou vidéo
  * créer un évènement
  * inviter les participants 
  * les participants peuvent enregistrer des dépenses et effectuer le partage des paiements sur le groupe
    * la répartition du paiement se fait par distribution de parts, si on met 1 partout la dépense est payée à part égale par tout le monde. On peut utiliser la précision que l’on veut, par exemple on peut indiquer les parts en euros. Il est possible d’indiquer une part de 0 pour ceux qui ne participe pas à une dépense.
    * le calcul de la répartition est mis à jour après chaque opération, en rouge ceux qui doivent de l’argent au groupe, en vert ceux qui doivent récupérer de l’argent du groupe

## version 0.2

### Todo
* revoir le front avec webpack
* mettre en place un backup de la DB vers S3
* fichier de log
* affichage d’un bilan par participant
* envoie de mail de bilan
* gestion erreur de saisie ou changement adresse mail
* gestion reset password (notification expiration)
* mode asynchrone de l’envoie des mails, il faut faire une commande symfony avec un cron
* certificat ssl
* update README avec des screenshots et user manual
* ergonomie calcul des parts
* passage en montant réel 
* faire une page dédiée mobile first
* montant réel avec possibilité de fixer la part à payer pour les utilisateurs et de répartir le reste en fonction des poids des autres, le poids 0 est toujours fixe par défaut

## version 0.3
### todo 
* version en anglais/français/allemand
* limitation 5 events / 100 opération

