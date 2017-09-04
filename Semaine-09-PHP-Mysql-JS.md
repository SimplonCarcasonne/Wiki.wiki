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
7. Ajouter à votre formulaire le traitement d'insertion de l'utilisateur
8. Ajouter une vérification avant l'insertion pour interdire l'insertion d'un utilisateur si l'email ou le pseudo existent déja en base.
9. Nous avons posé précédament des contraintes de validation du formulaire coté serveur ( PHP ) le fait de ne pas avoir posé de contraintes coté client nous a permis de les valider, vous allez maitnenant poser des contraintes de validation coté client ce qui permettra au client d'avoir une notification d'erreur plus rapide mais surtout d'éconnomiser des ressources coté serveur. La validation coté client se fait historiquement en JS mais avec les nouvelles normes nous pouvons maintenant faire la plupart des validations directement et très simplement en HTML ce qui est préférable quand on peut. [Voici de la doc](https://developer.mozilla.org/fr/docs/Web/Guide/HTML/Formulaires/Validation_donnees_formulaire)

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


## Jeudi


## Vendredi

