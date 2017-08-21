# Semaine 08

## Objectifs
* BDD:
  * Création tables avec clefs primaire et secondaires
  * Comprendre l'intégrité referentielle
  * Select avec jointures
* PHP:
  * Requeter et affichager les données depuis PHP grace à la librairie PDO
  * Introduction aux formulaires


***

## Lundi ( Objectif: concevoir, créer et requeter une BDD)
* Stand up meeting
* Creation d'un formulaire (POST):
  - Creer un formulaire avec la méthod POST qui envoie les informations vers la page "hello.php",
  - Inclure un input avec le name "age", de type number,
  - Inclure un input avec le name "prenom", de type text,
  - Inclure un input avec le name "nom", de type text,
  - La page "hello.php" affichera le message suivant : "Bonjour (nom) (prenom), tu as (age) ans
* Concevoir une base de données
  * Faire un MCD minimaliste d'un système de petites annonces avec les Entités: Rubrique(id_rubrique, titre), Annonce(id_annonce, titre, prix, description) , Utilisateur(id_utilisateur, prenom, nom)
  * En déduire le MPD c'est à dire le shéma des tables avec les clefs primaires et secondaires ( On souligne les clefs primaires et on met un # devant les clefs secondaires)
* Créer la base de données annonces-immo
  * Faire le script create-annonces-immo.sql de création des tables, puis executer le script
  * Faire le script insert-annonces-immo.sql d'insertion d'un jeu de données dans chaque table, puis executer le script
* Requeter la base de données annonces-immo
  * Requête sur une seule table
  * Introduction aux équi jointures pour requêter plusieurs tables
  * Révision des clauses WHERE pour filtrer et ORDER BY pour trier

## Mardi ( Objectif: réaliser un site PHP qui permet d'afficher chaque table)
* Stand up meeting
* Requeter et affichager les données depuis PHP grace à la librairie PDO
  * Créez un repertoire de travail ( site ): annonces-immo
  * Activer la librairie PDO dans votre php.ini
  * Créez un script rubriques.php dans le répertoire annonces-immo
  * Cherchez et utilisez PDO pour requeter ( SELECT ) la table rubrique depuis votre script rubriques.php
* Mettre en place un site php pour afficher chaque table
  * Utiliser bootstrap pour les mise en forme de la page et des tables
  * Mettre en place une structure de page (header, footer, section, nav)
  * Créer un menu de navigation dans la partie nav ou le menu sélectionné est mis en valeur
  * En fonction du menu sélectionné afficher la table correspondante en utilisant la structure et les classes bootstrap pour le formatage


## Mercredi ( Objectif: Inséfer des des données à l'aide des formulaire en PHP)
* Stand up meeting
* Restitution sur le travail réalisé, pb rencontrés...
* Introduction aux formulaires

## Jeudi

## Vendredi

