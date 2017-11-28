## Objectifs
- Symfony
  - Formulaire et validator
  - Entité avec relations
  - Utiliser un bundle externe: FOSUserBundle

***

## Lundi
- Etude doc sur les formulaires
- Révision de l'exercice de Mercredi dernier
  

## Mardi
- Mini projet Symfony ( avec restitution Mardi ou Mercredi de la semaine prochaine)
  - Manière de travailler:
    - Par groupe de 3 avec un lead technique
    - Phase de conception:
      - Diagramme des classes UML
      - Wireframes
      - Partage du travail ( Eventuellement election d'un scrum master)
  - Propostions, à vous de choisir un sujet parmi:
    - Site d'annonce
    - Bibliotheque
    - Ecommerce

- Fonctionalités du framework dont vous allez avoir besoin pour vos projets:
  - Gérer les connexions utilisateurs avec le FOSUserBundle
    - [Installation](https://symfony.com/doc/master/bundles/FOSUserBundle/index.html)
    - N'oubliez pas:
      - de parametrer la base de données associé à votre projet ( dans parameters.yml)
      - de générer la base de données ( bin/console doctrine:database:create)
      - de générer la table User ( bin/console doctrine:schema:update --force)
      - assurer vous que toutes les dépendances sont à jour ( composer update )
    - [Créer un utilisateur avec la ligne de commande]( https://symfony.com/doc/master/bundles/FOSUserBundle/command_line_tools.html)
    - Regardez les routes proposées par FOSUserBundle ( bin/console debug:router)
    - Allez sur la route correspondant au login pour essayer de vous connecter
  - Gérer les relations entre entités:
    - [Doc Symfony](https://symfony.com/doc/current/doctrine/associations.html)
    - [Openclassrooms](https://openclassrooms.com/courses/developpez-votre-site-web-avec-le-framework-symfony/les-relations-entre-entites-avec-doctrine2-1)
  - Faire un formulaire simple avec gestion de validation:
    - [Symfony](http://symfony.com/doc/current/forms.html)
    - [Open classrooms](https://openclassrooms.com/courses/developpez-votre-site-web-avec-le-framework-symfony/creer-des-formulaires-avec-symfony)

## Mercredi
- Training sur les deux sujets de la semaine
- Revision, anglais
- Formation HOC l'après-midi


## Jeudi




## Vendredi



