## Objectifs
- Installation et découverte du Framework Symfony

***

## Lundi
### Installation
- Installer le framework symfony en suivant la doc
- Installation et utilisation de composer pour mettre à jour les dépendances
- Lancement du serveur syfmony ( bin/console server:start)
- Vérification du bon fonctionnement sur le navigateur ( localhost:8000/ )



## Mardi
- Prise en main avec la doc et les tuto en lignes
  - [Tuto Symfony 3 sur openclassroom](https://openclassrooms.com/courses/developpez-votre-site-web-avec-le-framework-symfony)
  - [Tutos sur le site de Symfony](https://symfony.com/doc/current/index.html)

## Mercredi
- Création d'une Entité et mapping avec une table de base de données
  - [Tuto en anglais](https://symfony.com/doc/current/doctrine.html)
  - Voici les étapes:
    1. Créez un projet vierge que vous appelez test par exemple
    2. Définissez un nom, user et pwd pour la base de données associée au projet dans le fichier parameters.yml
    3. Générez la base de donnée avec la commande symfony ( doctrine:database:create )
    4. Vérifiez que la base a bien été créée dans mysql
    5. Creez une entité Product à l'aide du générateur ( doctrine:generate:entity  )
      - Attention le nom de l'entité doit être précédé de son bundle: AppBundle:Product
      - Le générateur vous propose de manière itérative de créer des propriété à l'entité définissez les propriétés suivantes:
        - name de type string
        - price de type float
        - description de type text
    6. Une fois l'entité créée vérifiez ce qu'a généré Syfmony dans le répertoire Entity associé au bundle AppBundle
    7. A partir de cette entité générez la table associée:
      - Allez dans l'entité Product pour redéfinir le nom de la table en pro_product ( l'annotation juste au dessus de la classe)
      - Générez la table associé à l'entité avec la commande doctrine:schema:update
        - Regardez le commentaire de cette commande
        - Utilisez la d'abord avec l'option --dump-sql pour voir le SQL qui va être exécuté sur la base
        - Utilisez ensuite avec l'option --force pour forcer l'exécution de ce sql
        - Allez vérifier en base que votre table a bien été créée
    8. Pour vous montrer jusqu'où peut aller symfony dans la génération automatique nous allons générer le CRUD pour cette entité
      - Renseignez vous sur ce qu'on entends par CRUD
      - Utilisez la commande doctrine:generate:crud
      - Cette commande vous a généré un controleur, allez voir toutes les actions et leur routes associées pour les tester
      - Vérifier les actions ( ajout, modification, suppression ) que vous opérez que cela est bien pris en compte dans la base de données.
      - Bien sur la commande CRUD doit être utilisée avec précaution, souvent les interfaces pour modifier les entitées seront réalisées par le dévelopeur sur mesure pour correspondre exactemment au besoin du client.

## Jeudi
- Refaire l'exercice de Mercredi en partant de 0


## Vendredi
- Faite du Learning by teaching pour ceux qui en ont besoin
- Live programming sur l'exercice de Mercredi


