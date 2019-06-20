# Bloc note 

Liste des idées à creuser ...

* offrir une api permettant d'intégrer un compte dans un autre site web ou application
  * affichage du bilan d'un compte
  * affichage d'un formulaire pour entrer une opération sur un compte
  * générer des liens avec login automatique
  * afficher le nom de l'utilisateur dans les pages pour un controle, voir si on est bien qui on pense être
* mettre une requête ajax toutes les minutes (à gérer en fonction du trafic) dans la home pour update tableau de bord et log activité en back
* installer un client mail pour admin@dichipot.com
   * faire une lambda pour envoyer une réponse automatique
* créer image docker prête à déployer
* PB mot de passe dans la commande cron de backup de la DB
   * faire un fichier qui donne les credentials
   * voir  comment faire sur la EC2
* se rappeler du user 
   * au login
   * dans form reset mettre l’adresse utilisée dans la tentative de login
* utiliser un cognito de test ? pour ne pas “salir” le cognito de prod
* personnalisation
   * image pour user
   * utiliser une photo (et/ou une couleur) pour background event
* page de compte utilisateur
* rotation fichier de log apache
* ergonomie saisie opération
   * faire un affichage de la somme à répartir et le maintenir à jour en fonction des valeurs saisies dans le formulaire
* revoir les contraintes sur les collection au niveau front
   * adresse mail unique pour event
   * pseudo unique pour event
   * pas de somme nulle pour les parts dans création d'opération
* version en anglais/français/allemand et configuration événement pour les monnaies
  * euros €
  * dollars $
  * livres £
* configuration des  notifications pour les participants
* rendre visible les derniers changements (pastille ‘new’, ‘updated’), faire un log des modifications