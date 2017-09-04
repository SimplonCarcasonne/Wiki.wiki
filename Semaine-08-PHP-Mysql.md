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
  * Mettre en place une structure de page (header, footer, section, nav) que vous afficherez dés l'arrivée dans votre site, sur index.php
  * Créer un menu de navigation dans la partie nav ou le menu sélectionné est mis en valeur, les menus seront les suivants:
    * Liste Annonceurs ( lien vers la page annonceurs.php qui affichera les données de la table Utilisateur)
    * Liste Rubriques ( lien vers la page rubriques.php qui affichera les données de la table rubrique)
    * Liste Annonces ( lien vers la page annonces.php ou l'on affichera pour chaque annonce le titre de la rubrique, les détails de l'annonce et l'annonceur ).
  * En fonction du menu sélectionné afficher dans la partie section le résultat de la requete sur la ou les tables correspondante en utilisant la structure et les classes bootstrap pour le formatage. Afficher dans la partie header un titre correspondant à la page sélectionnée. Afficher dans la partie nav les menu de navigation avec une mise en valeur du menu actuellement sélectionné.
  * A cette étape vous vous trouvez sans doute avec une redondance du code de mise en forme HTML de la structure de la page que vous allez retrouver dans chaque page: annonceurs.php, rubriques.php et annonce.php. Nous allons maintenant faire en sorte que cette structure se trouve qu'à un seul endroit afin de rendre notre code plus propre et facilement maintenable:
    * Créez un fichier layout.php qui contiendra uniquement et entièrement la structure de notre page HTML et pour chaque section affichera une variable correspondante. Par exemple pour header: <header> <?php echo $header; ?> </header>
    * Ajoutez ce layout.php à la fin de chacune de vos page php de la manière suivante: include('layout.php');
    * L'include a pour effet d'inclure la page passée en paramètre dans la page actuelle et à l'endroit même où vous faites cet include.
    * Dans chaque page ou vous avez fait l'include du layout.php vous n'avez plus qu'à remplir au préalable les variables utilisées dans layout.php: $nav, $header, $section ...
    * Vous pouvez testez l'utilité du layout en le modifiant ( ex: modification de structure ou de css) et vous verrez que toutes les pages prendront en compte votre modification à un seul endroit...

## Mercredi ( Objectif => PHP: Utilisation de Layout, SQL: Requete avec jointures)
* Faire une page layout.php et y mettre toute la structure de la page commune à toutes les pages du site.
* Utilisez ce layout dans toute vos pages ( include )
* Autre possibilité utiliser le layout dans l'index.php et passer la page à afficher en parametre de l'URL
* Point sur Requete SQL avec jointures


## Jeudi ( Objectif: Utilisation des formulaires pour la recherche et l'insertion)
* Stand up meeting
* Restitution sur le travail réalisé, pb rencontrés...

### Les Formulaires
1. Préparation de votre espace de travail
  * Créez un répertoire de site que vous appelerez test-formulaire
  * Créez la page index.php qui servira de menu basique pour vous rediriger vers chaque cas pratique.
  * Pour chaque cas pratique vous ajouterez une page php correspondant à l'exercice et vous ajouterez dans index.php un hyperlien pour rediriger vers cette page.
2. Formulaire basique formulaire1.php
  * Vous créez la page formulaire1.php et le lien dans vers cette page dans index.php
  * Dans formulaire1.php ajoutez un formulaire basique <form> avec juste un input de type text pour la saisie et un input de type submit pour le bouton de validation. Testez le formulaire et observez ce qu'il se passe ( dans la barre d'adresse du navigateur) quand vous saisissez une valeur puis validez en cliquant sur le bouton.
  * En fait le comportement par défaut d'un formulaire (si vous ne précisez rien dans ses attributs action et method) est qu'au moment où vous cliquez sur le bouton submit il va revenir sur la page emmetrice du formulaire ( formulaire1.php ) en lui passant les parametres/valeurs des inputs du formulaire.
  * Traitez les trois cas possible courrants lors de l'affichage d'un formulaire en affichant un message qui précise l'état dans lequel on est:
    * Affichage du formulaire
    * Soumission d'un formulaire avec des valeurs non reseignées ou non valide
    * Soumission d'un formulaire avec des valeurs valide ( afficher ces valeurs )
3. Deux problèmes de sécurité:
  * Essayez d'immaginer un ou même les deux problèmes de sécurité que l'on peut rencontrer en l'état actuel du formulaire. Indice pour le premier pb immaginez que l'utilisateurs saisisse son mot de passe... Indice pour le deuxième pb immaginez qu'un utilisateur malveillant saisisse autre chose que du simple texte dans votre input, par exemple du html, pire du javascript...
    * Voir le cas pratique d'un mot de passe
    * Voir le cas pratique d'injection
      * Injection Javascript: Autrement appelée Faille XSS
      * Injection SQL
  * Bonnes pratiques pour palier au pb de sécurité:
    * htmlspecialchars: Pour échapper le code HTML, il suffit d'utiliser la fonction htmlspecialcharsqui va transformer les chevrons des balises HTML<>en&lt;et&gt;respectivement. Cela provoquera l'affichage de la balise plutôt que son exécution.
    * sprintf: Lorsque vous avez a créer une chaine de caractère qui utilise des variables pour constituer une requête SQL, utiliser systématiquement cette fonction plutot que les opérateurs de concaténation.


## Vendredi
  * Formulaire de recherche

