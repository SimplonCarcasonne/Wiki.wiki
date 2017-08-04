# Semaine 05

## Objectifs
* Comprendre la portée des variables et des fonctions
* Apprendre à manipuler 'this'


***

## Lundi
* Atelier JS&JQuery


## Mardi
* Atelier JS&JQuery


## Mercredi
* Faire un formulaire et faire un traitement javascript d'affichage
  * Créez trois imput prenom, nom, age avec leurs label associés
  * Créez un bouton "Valider"
  * Lors du clic on affiche dans un paragraphe sous le bouton la phrase suivante:
  "Vous vous appelez <prenom> <nom> et vous avez <age> ans."
  * Créez un bouton "Ajouter Personne" qui affiche la nouvelle personne dans un tableau HTML

  ```javascript
  var prenom ="",
    nom="",
    age=0;

  var tableRows = "";
  var tableHeader = "<tr><th>Prenom</th><th>Nom</th><th>Age</th></tr>"

  $("button").click(function(){
    prenom = $("#prenom").val();
    nom = $("#nom").val();
    age = $("#age").val();

    tableRows += "<tr><td>" + prenom + "</td><td>" + nom +
                  "</td><td>" + age + "</td></tr>";

    $("#message").html("<table>" + tableHeader + tableRows + "</table>");
  });
  ```

* Faire un jeu de Morpion
  * Penser à versionner votre projet sur github
  * Utiliser Bootstrap pour définir la grille du morpion avec une taille responsive (une case occupe 2 colonnes pour les tablettes et ordinateurs et 4 colonnes pour un mobil)
  * Utiliser deux images libre de droit qui iront dans les cases cliquées
  * Utiliser JQuery pour gérer les événements clics utilisateurs

## Jeudi
* Morpion suite
  * Vérifier à chaque clic si l'utilisateur a gagné
  * Demander au début de la partie les noms des joueurs ainsi que le nombre de partie à jouer
  * Afficher le joueur en cours
  * Afficher le score des deux joueurs
  * Une fois le nombre de parties écoulé mettez un message pour le gagnant

## Vendredi
* Morpion suite
  * Remplacer les modales du prompt JS par une modale bootstrap
  * Commentez votre code
  * Refactoring de votre code
    * Mettez tout votre code dans une fonction main que vous appelez avec Jquery
    * Regroupez les parties de cotre code dans des fonctions quand ça a du sens
  * Learning by Teaching

