# Semaine 05

## Objectifs
* Découverte des objets en Javascript
* Découverte des bases de données avec Mysql

***

## Lundi
* Création et utilisation d'objets en javascript
  * Un tuto sur [openclassrooms](https://openclassrooms.com/courses/dynamisez-vos-sites-web-avec-javascript/les-objets-5)
  * La doc sur [MDN](https://developer.mozilla.org/fr/docs/Web/JavaScript/Guide/Utiliser_les_objets)
  * Testez vous même la définition d'objets avec attributs et méthodes ( constructeur )
  * Testez l'instanciation d'objets ( new ) et l'utilisation

* Exercice avec les objets: Gestion d'une classe d'école
  * Consignes pour l'exercice:
    * faites l'appel des methodes avec les valeur dans votre programme ( pas besoin d'utiliser le prompt)
    * faites l'affichage avec des console.log dans un premier temps
  * Créer un objet Eleve
    * Avec les attributs: id, prenom, nom, sexe, age
    * Un constructeur avec les parametres correspondants aux attributs
    * Une méthode affiche() qui affiche Monsieur/Madame Prenom Nom
  * Créer un objet Classe
    * Attributs: curIdEleve ( un incrément qui servira pour définir l'id unique de l'élève), eleves ( le tableau qui contiendra les élèves)
    * Avec un constructeur sans parametres, qui initialise les attributs curIdEleve à 1 et eleves à tableau vide []
    * Une methode addEleve( prenom, nom, sexe, age ) qui ajoute un élève  (l'id de l'élève sera défini à partir de l'attribut curIdEleve) et incrémente curIdEleve.
    * Une methode compteEleve( sexe ) qui compte le nombre d'eleve en fonction du sexe ( A pour tous, M pour hommes et F pour Femme)
    * Une methode afficheEleves qui affiche tous les élèves ( en utilisant la méhode affiche de chaque éleve)
    * Une méthode afficheStatClasse qui affiche le nombre total de la classe, le nombre de femme, le nombre d'homme, la moyenne d'age
    * Ajouter une méthode ageMax() qui retourne l'age le plus vieux et utilisez cette nouvelle méthode pour afficher l'age le plus vieux dans afficheStatClasse.



## Mardi
* Entrainement/Learning by teaching
  * Exercez vous sur les sujets javascript que l'on a vu ensemble
  * Inventez ou trouvez de petits exercices

* Exemples d'exercices JS:
  * Fonction bonjour( prenom, nom)
    * Faire une fonction que vous appelerez bonjour
    * Qui prend en paramètre le prénom et le nom
    * Qui affiche une alert() avec comme texte par exemple: "Bonjour Prénom Nom comment allez vous?"

  * Fonction compteToNombre( nombre )
    * Faire une fonction qui s'appelle compteToNombre
    * qui prends en parametre nombre
    * qui va compter de 1 à nombre et l'afficher dans la console ( utiliser une boucle for)
    * faire la mème chose en définissant une valeur par défaut à nombre et tester

  * Fonction operation( param1, param2 )
    * Avant la fonction operation faite deux fonctions une addition qui retourne le résultat de l'addition et l'autre multiplication qui retourne le résultat de la multiplication ( return )
    * Faite la fonction operation qui va demander à l'utilisateur de saisir deux valeurs ( prompt ) puis se servir des deux fonctions précédente pour afficher l'addition et la multiplication dans une alert.
    * Rajouter la division mais pour la division n'appelez la fonction que si le param2 est supérieur à 0 ( car on ne peut pas diviser par 0), mettez un message explicatif

  * Objet peroquet
    * Faire un objet peroquet avec un constructeur sans arguments
    * Dans l'objet définissez un attribut memoire que vous initialisez à chaine vide ( "") qui constituera la mémoire du péroquet
    * Dans l'objet définissez aussi une methode ecoute( phrase ) qui constituera le comportement d'écoute du peroquet, dans cette methode vous lancerez un prompt pour sauvegarderez la phrase dans la memoire.
    * Dans l'objet définissez enfin une methode repete() qui répetera 3 fois ce qu'il a en mémoire et l'affichera dans la console.



## Mercredi
* Atelier Base de données

## Jeudi
* Présentation du tire pro
* Atelier Base de données

## Vendredi
* Restitution sur ce qui a été appris sur les base de données
* Introduction au Modèle Conceptuel de données ( MCD)
  * Présentation de la méthode Merise
  * Le MCD ou Modèle Entité Association
    * Entité, définir l'entité avec ses attributs
    * Relation (  ou Association ), penser à mettre un verbe unique
    * Cardinalités, les plus courantes: 0,1 ou 1,1 ou 0,n ou 1,n
    * Savoir lire une cardinalité
    * Attention aux références circulaires
  * Exercices MCD seuls puis en groupe avec restitution au tableau
    * Amazon ( Client, Commande, Article )
    * Cinema ( Film, Client, Séance, Salle )
    * Lycée ( Eleve, Professeur, Cours, Matière, Salle )
    * Hopital ( Chirurgien, Patient, Salle, Opération )


