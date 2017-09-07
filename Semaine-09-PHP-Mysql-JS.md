# Semaine 09

## Objectifs
* PHP
  * Validation formulaire coté client et coté serveur
  * Gérer une connexion et une session
* AJAX :
  * Découverte de l'asynchrone
  * Retour sur les callbacks
  * Requeter une API distante
  * Comprendre le "Client - Serveur"
  * Le JSON (AJAJ)

***

## Lundi ( Objectif => Formulaire d'insertion, validation du formulaire coté serveur)
* Ajouter trois champs à la table uti_utilisateur ( pour cela écrire et exécuter une requete ALTER TABLE d'ajout dans workbench ou en ligne de commande mysql ):
  * uti_pseudo VARCHAR(50)
  * uti_password VARCHAR(255)
  * uti_email VARCHAR(255)
* Créer une page ajout_utilisateur.php
1. Mettre en place le formulaire (post) avec tous les champs nécessaires
2. Prévoir une double saisie du mot de passe ( Permet d'avoir plus d'assurance que l'utilisateur a bien saisi le mot de passe qu'il souhaite )
3. Mettre en place le test si le formulaire est soumis que les deux mots de passes soient saisis et identiques et de taille minimale de 8 caractère si non renvoyez le formulaire avec un message adequat.
4. Si le formulaire est soumis avec tous les champs renseignés correctement afficher les valeurs en faisant un var_dump de la superglobale $_POST pour tester.
5. [Lire un peu de doc sur le cryptage de mot de passe](http://php.net/manual/fr/faq.passwords.php)
6. Utiliser la fonction [password_hash](http://php.net/manual/fr/function.password-hash.php) pour crypter votre mot de passe puis lancer votre formulaire pour voir le résultat du cryptage.
7. Ajouter à votre formulaire le traitement d'insertion de l'utilisateur. Pensez à bien encoder les valeurs récupérées des superglobales pour la sécurité afin d'éviter toute injection de code malveillante. Utiliser pour cela la fonction htmlspecialchars.[Lire cette bonne explication](http://christianelagace.com/php/htmlspecialchars-ou-htmlentities-pour-se-proteger-contre-certaines-attaques-xss/)
8. Ajouter une vérification avant l'insertion pour interdire l'insertion d'un utilisateur si l'email ou le pseudo existent déja en base.
9. Nous avons posé précédemment des contraintes de validation du formulaire coté serveur ( PHP ) le fait de ne pas avoir posé de contraintes coté client nous a permis de les valider, vous allez maintenant poser des contraintes de validation coté client ce qui permettra au client d'avoir une notification d'erreur plus rapide mais surtout d'éconnomiser des ressources coté serveur. La validation coté client se fait historiquement en JS mais avec les nouvelles normes nous pouvons maintenant faire la plupart des validations directement et très simplement en HTML ce qui est préférable quand on peut. [Voici de la doc](https://developer.mozilla.org/fr/docs/Web/Guide/HTML/Formulaires/Validation_donnees_formulaire)

* La correction sur github (à terminer) est ici: [test-formulaire](https://github.com/SimplonCarcasonne/test-formulaire)

## Mardi ( Objectif: La notion d'asynchrone, le JSON, AJAX )

* Stand up meeting

*  Exercice 1 :
   - Faire une requête AJAX (API sur le pc formateur) avec Jquery pour récupérer le fichier JSON.
   - Si erreur, afficher un message pour prévenir l'utilisateur (interdiction des alert, prompt...), manipuler le DOM pour l'afficher.
   - Si réussite, afficher les informations récupéré.

*  Exercice 2 :
   - Créer un bouton 'envoyer' dans votre page HTML.
   - Rajouter un événement click sur votre bouton (JS).
   - En callback de cette événement :
     * Envoyer une requete AJAX (Jquery) en POST  (API sur le pc formateur) qui envoie comme data un objet
       comme celui-ci : {nom:'mon-nom', prenom:'mon-prenom', content:"une phrase vous concernant"}.
     * Afficher un preloader dans votre page html.
   - En réponse de votre requête retirer le preloader de votre page html et grace à une requête AJAX
     en GET et le paramètre "name" contenant le "nom+prenom" d'un de vos camarade, récupérer et afficher
     le contenue de la clé "content" obtenue dans l'objet reçu en réponse.

* Exercice 3 :
  - **Pas de step pour cette exercice, a vous de jouer**.
  - Utiliser l'API [OpenWatherMap](https://openweathermap.org/api) pour afficher la météo de Carcassonne sur
  les trois prochain jours.

## Mercredi ( Objectif => Gérer une connexion et une session)
* Stand up, restitution sur Ajax
* Correction Live programming de l'exercice de Lundi
* Découverte des sessions
  * Répondez aux questions suivantes:
    * Qu'est-ce qu'une session en php?
    * Comment démarrer et détruire une session?
    * Comment peut-on enregistrer/récupérer des valeurs de session?
    * Où et sous quelle forme sont sauvegardées physiquement les sessions?
  * Exercice 1:
    * Faire une page php qui lance une session et qui ajoute la variable de session nombre de passage: nb_passage.
    * Cette variable sera incrémentée à chaque passage et affichée
    * Testez avec des F5
    * Allez vérifier où se trouve le fichier généré par votre session et son contenu.
  * Exercice 2:
    * Clonez dans votre répertoire web le repository [test-formulaire](https://github.com/SimplonCarcasonne/test-formulaire)
    * Vous avez vu que lorsqu'on insere avec succès un utilisateur on redirige vers la page ( avec header('Location: ajout_utilisateur.php')) pour revenir à un formulaire vierge mais du coup on perd aussi le message comme quoi l'utilisateur a bien été inséré. Vous allez palier à ce problème en utilisant la session. Pour cela vous allez créer une variable de session flash_message qui permettra de transmettre d'une page à l'autre un eventuel message à afficher une seule fois. Procedez comme suit:
    * Ajoutez l'activation de la session sur la page ajout_utilisateur.php
    * Si $_SESSION["flash_message"] n'exite pas définissez là
    * Si elle existe et qu'elle contient un message afficher le message puis affectez lui une chaine vide
    * A l'endroit ou nous avions défini un message de succès d'insertion utilisateur settez cette variable de session avec le message en question.
    * Testez...
  * Exercice 3: Mise en place d'une connexion utilisateur
    * Faite une page connexion.php avec un formulaire de connexion avec un champ pseudo un champ mot de passe et un bouton Connexion.
    * Récupérez l'utilisateur correspondant au pseudo dans la base de données
    * Vérifiez que le mot de passe correspond bien
    * Si erreur affichez le message correspondant: Utilisateur innexistant si le pseudo n'existe pas ou mot de passe invalide si l'utilisateur existe mais que le mot de passe n'est pas correct.
    * Si le mot de passe est valide:
      * Démarez une session
      * Définissez les variables de session suivantes: uti_oid, uti_pseudo
      * Affichez un message de Bievenue: "Bonjour <uti_pseudo> vous êtes bien connecté. Pour accéder au menu a href='index.php'>cliquez ici /a"
    * Faites en sorte dans toutes les pages que si l'utilisateur n'est pas connecté ( variable de sessioin uti_oid et uti_pseudo non défini) on soit redirigé vers le formulaire de connexion. Si l'utilisateur est connecté affichez son Prénom en haut à droite avec un bouton déconnexion qui renvoi vers une page déconnexion.php
    * Faites une page déconnexion.php qui détruit les variables de sessions et redirige vers la page de connexion...


## Jeudi ( Objectifs: Mise en oeuvre espace connecté et utilisation table nn)
* Projet messagerie
  * Travail en groupe de 2/3 pour la réalisation de la messagerie
    * Possibilité de se séparer le travail Vue(HTML)/Logique(PHP) ou de travailler en pair programming
    * Les groupes sont envoyés sur slack
  * Définition du modèle
    * Faire un Modèle Conceptuel de données pour la mise en oeuvre d'une messagerie. Deux entités nécessaires: utilisateur et message.
    * En déduire le Modèle Physique des tables.
    * Reprise de la modélisation au tableau afin d'être tous synchronisé sur une même base.
    * Création d'une base de donnée "messagerie" avec les tables nécessaires.
  * Préalable à lire:
    * Hormis les pages index.php et connexion.php toutes les autres pages ne sont accessible que si l'utilisateur est connecté ( c'est à dire qu'au moins la variable de session $_SESSION['uti_oid'] soit setté et contienne une valeur).
    * Pour la mise en place de la connexion vous pouvez vous inspirer du cours précédent et si non le formateur vous donnera des indications.
  * Création de votre repository avec les fichiers suivants
    * index.php : redirige vers connexion.php
    * connexion.php : affiche un formulaire pour se connecter
    * deconnexion.php : n'affiche rien, cette page à pour but de détruire les variables de session et la session puis redirige vers connexion.php
    * utilisateurs.php : affiche la liste des utilisateurs avec un bouton
    * create_message.php?uti_oid=1 : création d'un message à destination de l'uti_oid 1
    * sent_messages.php?uti_oid=1 : affiche tous les messages envoyé par l'uti_oid 1
    * received_messages.php?uti_oid=1: affiche tous les messages reçus par l'uti_oid 1
    * message.php?mes_oid=1 : affiche le message mes_oid=1



## Vendredi (Objectif découvert des API, AJAX)

* Programme de placement aléatoire:

    - Récupérer les différentes informations en format JSON depuis cette google sheets :
     [ici !](https://docs.google.com/spreadsheets/d/1-oYlvGP573O4ml4AzgapLhK_KoEqlfDIzvSnWz48_nQ/edit#gid=0)
    - Créer une table ressemblant à la table de la salle de formation et les deux petites tables annexes.
    (HTML/CSS)
    - Créer un programme qui permet de placer aléatoirement les noms/prénoms récupéré depuis la google
    sheets, autour de la table principal et la deux personne pour la secondaire.

* Annuaire Marvel :

  - Inscription sur [API Marvel](https://developer.marvel.com/)
  - Avec les différents heros Marvel récupéré grace à l'API créer un annuaire de A à Z.
  - Paginations tout les 5 héros!

  [Wireframe](https://drive.google.com/drive/u/0/folders/0AOlg9GeUbxSmUk9PVA)



