# Semaine 07

## Objectifs

***

## Lundi
* Travail de révision à distance: JS Objet
stysteme de petites annonces immobilières en Java Script, avec les Rubriques et sous-rubriques ci-dessous:
IMMOBILIER ( Vente, Locations, Colocations )
VACANCES ( Gites, Hotels, Campings )
1. Faire le Modèle Conceptuel de Données ( Merise ) avec les Entités Annonce et Rubrique
2. Définissez un objet JS pour l'Annonce et un autre pour la Rubrique ( pour la rubrique pensez à mettre un id et un id_parent qui permet de pointer sur la rubrique parente s'il y en a une )
3. Initialisez un tableau d'objet Rubrique dont vous mettez les valeurs en dur dans votre script avec les valeurs des rubriques cité ci-dessus.
4. Mettez en place un bouton "Ajouter annonce" qui lancera l'ouverture d'une boite modale Bootstrap contenant un formulaire de saisie d'une annonce avec un bouton "Valider"
5. Le bouton "Valider" aura pour effet d'ajouter un objet Annonce dans un tableau d'annonce que vous aurez défini en global au préalable
6. Ajoutez un autre bouton "Afficher annonces" Qui affichera un tableau HTML Bootstrap avec l'ensemble des annonces classées par Rubriques et Sous Rubriques, Pensez à mettre en header de tableau les libellés suivants: Rubrique, Sous Rubrique, Titre annonce, Annonce
7. Si vous avez encore du temps Remplacez la colonne Annonce du tableau précédent par un bouton "Afficher détail annonce" qui ouvrira une autre boite modale avec les informations suivantes suivies d'un saut de ligne à chaque fois: Rubrique, Sous Rubrique, Titre annonce et l'Annonce textuelle....

## Mardi
* Ferié

## Mercredi
* Suite Exercice Annonce immobilières JS


## Jeudi
* Annonces Immobilières JS
  * Revu de l'exercice en live programming: [annonce-immo repository](https://github.com/SimplonCarcasonne/annonce-immo)
  * Refactoring en approche plus orientée objet

* Découverte du développement Backend
  * Cherchez les concepts backend suivant:
    * Client-Serveur
    * Développement, techno Backend vs Frontend
    * HTTP
    * Requete et réponses HTTP
    * Trouvez des noms de clients HTTP et de serveurs HTTP
    * Que signifie un serveur LAMP
    * Qu'est ce que PHP
  * Préparation espaces de travail pour vos sites PHP
    * Installation LAMP ( déja fait )
    * [Suivre le tuto de mise en place sur Ubuntu](https://doc.ubuntu-fr.org/tutoriel/lamp_repertoires_de_travail)
    * Redémarer votre serveur apache: sudo service apache2 restart
    * Ouvrez un navigateur et saisissez l'adresse de votre serveur local: 127.0.0.1
  * Votre première page php
    * Créez un repertoire mon-premier-site-php sur /media/www-dev/private/
    * Ajoutez un fichier index.php
    * Ecrivez une page html basique à l'intérieur
    * Dans le body
      * Mettez une ligne:
      ```
        <p>Ceci est une ligne écrite en HTML</p>
      ```
      * Ajouter une ligne à la suite:
      ```
        <p><?php echo "Ceci est une ligne PHP"; ?><p>
      ```
    * Visualisez le résultat dans votre navigateur sur 127.0.0.1/private/mon-premier-site-php


## Vendredi ( Objectifs => Découverte php)
  * Paramétrage de php => Objectifs voir où se trouvent les paramètres et savoir les modifier
    * Activer le display_errors pour afficher les erreurs
  * Découverte pratique PHP
  1. Passage de parametre dans l'URL => Objectif: transmettre des valeurs à PHP
    * Trouver comment passer des valeurs au serveur depuis le client dans l'URL
      * mon-premier-site/hello.php?nom=de soos&prenom=Pierre
    * Trouver comment récupérer ce paramètre coté serveur dans votre script PHP
  2. Creez une page addition.php qui renvoi le résultat d'addition de 2 parametres d'URL. ex: addtion.php?operande1=10&operande2=20 => Objectif faire une opération en php
  3. Créez une page tranche-age.php?nom=Pierre&age=41 qui affiche :
    * Si age > 0 && age < 18 : Pierre est mineur
    * Si age >= 18 && age < 65 : Pierre est majeur
    * Si age >= 65 && < 140 : Pierre est retraité
    * Sinon : Erreur, Pierre a un age non valide ( affichez l'age )
  4. Ajouter une vérification à l'exercice 3
    * prévoyez un test de la variable age avec la fonction is_numeric( age )
  5. Calculatrice
    * Créez un fichier calculatrice.php
    * vous devez pouvoir passer les parametres suivants :
      typeOperation, operande1 et operande2
    * Dans votre script php, en fonction de typeOperation (m pour multiplier, a pour additioner, s pour soustraire, d pour division) renvoyez le résultat adéquat avec un message d'erreur si le typeOperation n'est pas reconnu. Utiliser dans un premier temps la structure de controle if de php.
  6. Refactoring de la Calculatrice avec la structure de controle switch case
    * Faite une recherche de comment on utilise la structure switch case en PHP
    * Remplacez votre structure if par la structure switch case
  7. Présentation des tableaux
    * Tableau standard et parcours avec la boucle for
    * Tableau associatifs et parcours avec la boucle foreach
  8. Définir une fonction en PHP ( pareil qu'en Javascript )
    * Faire un refactoring de votre calculatrice en créant des fonctions:
      * addition($val1, $val2)
      * multiplication($val1, $val2)
      * etc...
    * Utilisez ces fonctions


