# Semaine 09

## Objectifs
* Validation formulaire coté client et coté serveur
* Gérer une connexion et une session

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
5. [Lire un peu de doc sur le cryptage de mot de passe]('http://php.net/manual/fr/faq.passwords.php')
6. Utiliser la fonction [password_hash]('http://php.net/manual/fr/function.password-hash.php') pour crypter votre mot de passe puis lancer votre formulaire pour voir le résultat du cryptage.
7. Ajouter à votre formulaire le traitement d'insertion de l'utilisateur
8. Ajouter une vérification avant l'insertion pour interdire l'insertion d'un utilisateur si l'email ou le pseudo existent déja en base.


## Mardi ( Objectif => Gérer une connexion et une session)


## Mercredi


## Jeudi


## Vendredi

