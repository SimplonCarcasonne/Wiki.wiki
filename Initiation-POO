

## POO

## 1) POO, Encapsulation
- Créer une classe Voiture
    - Propriétés ( définissez les en public pour commencer )
        - indicateurKilometrique : Nombre de kilometre parcourus
        - contenuReservoir : volume en litre du reservoir
        - indicateurReserveRouge: true pour dire que le volume est inférieur à 10 litres, false si non
    - Methodes  
        - un constructeur qui initialise les propriétés
        - fairePlein() qui met le contenu reservoir à 50 litres.
        - avancer(nombreKilometre) 
            - qui fait avancer la voiture de nombreKilometre ( modifie indicateurKilometrique)
            - baisse le contenuReservoir en sachant que la voiture consomme 5 litres aux 100
- Testez votre classe
    - Instanciation
    - Appel méthode fairePlein()
    - Appel méthode avancer(900)
    - Utiliser var_dump pour voir l'état de la voiture
    - Maintenant au lieu d'utiliser fairePlein ajouter 20 litres à votre voiture: $voiture->contenuReservoir += 20
    - Utiliser var_dump pour voir l'état de la voiture, que constatez-vous?
    - Appel formateur pour faire un point et voir en quoi va consister l'encapsulation pour
        - sécuriser les données qui doivent l'être
        - rendre possible une suite d'action avant ou après la manipulation de données

### 2) POO, Heritage et diagramme de classe UML
- [Graphikart](https://www.grafikart.fr/formations/programmation-objet-php)
- Ecoute ensemble de plusieurs chapitres suivi de commentaires et cas pratiques.
- Présentation de l'Heritage avec une approche UML
  - Définition de UML: [Unified Modeling Language]("https://fr.wikipedia.org/wiki/UML_(informatique)")
  - Présentation de la modélisation d'une classe
    - Zone1: Titre de la classe
    - Zone2: Propriétés avec visiblité ( +, #, -) et types
    - Zone3: Methodes avec visibilité (+, #, )
  - Modéliser sur une feuille deux classes: Velo et Voiture mise cote à cote ( prévoir espace pour la classe mère dans un second temps). 
    - Ajouter quelques caractéristiques ( propriétés) et comportements ( methodes ) associés.
  - Que pouvez-vous observer?
    - Similarité de certains attributs, methodes
    - Ce sont tous les deux des véhicules
  - Introduire à l'héritage qui va permettre de factoriser les éléments communs
    - Créer une classe Vehicule dont hérite les classes Velo et Voiture
  - Implémenter le Diagramme de classe en php
    - Un fichier par classe
    - Faire des require_once pour ne pas inclure les fichiers en double
    - Utiliser le mot clef extends pour mettre en place le mécanisme d'heritage
    - Réaliser l'implémentation du modèle et de le tester
    - Appel formateur pour faire un point

## 3) POO, Polymorphisme
- Ajouter les méthodes publiques suivante à la classe Voiture
  - demarerMoteur()
  - eteindreMoteur()
  - passerVitesse(numéroVitesse)
  - debrayer()
  - embrayer()
- Ajouter la methode publique suivante à la classe Velo
  - pedaler()
- Testez vos méthodes
  - Pour chaque méthode des deux classes filles faire un affichage de ce qu'elles font: exemple echo "J'embraiye" pour embrayer.
  - Instancier une Voiture et un Vélo puis utiliser les méthodes pour voir leur bon fonctionnement.
- Création d'une méthode abstraite dans la classe mère
  - Chercher qu'est-ce qu'une méthode abstraite. A quoi cela oblige les classes qui héritent d'une classe mère contenant une méthode abstraite?
  - Dans la classe Vehicule définissez la méthode abstraite avancer()
  - Essayer d'instancier une classe fille, que se passe-t-il?
- Implémenter une méthode abstraite
  - Redéfinissez la methode avancer() dans les classes filles avec leurs implémentations propres ( On ne fait pas avancer de la même manière une voiture et un vélo)
  - Essayer maintenant d'instancier une Voiture et un Vélo et utiliser leur méthode avancer();
  - Faite un tableau qui contient 5 véhicules ( par exemple trois vélos et deux voitures) puis parcourez ce tableau de Véhicule en faisant avancer chaque item. Ce dernier exemple illustre bien la notion de Polymorphisme ( qui veut dire en Latin: Poly=Plusieurs et Morphisme=Forme). Vous venez de traiter ( faire avancer ) les items d'un tableau de Véhicule qui ont plusieurs forme: Vélo ou Voiture et chaque Véhicule réagit différement suivant qu'il est une Voiture ou un Vélo.

## 4) Les types d'association en POO:
- Trois types d'association en POO:
    - Composition: L'objet composant fait parti uniquement de l'objet hote et est lié à son cycle de vie. Exemple: le Chassis d'une Voiture
    - Agregation: L'objet agrégé fait parti de l'objet hote mais peut faire parti d'autres hotes, il n'est pas lié au cycle de vie de l'objet hote. Exemple les roues d'une voiture.
    - Association: L'objet associé ne fait pas parti à proprement parler de l'objet hote mais entretien une relation avec lui, il n'est pas non plus lié au cycle de vie de l'objet hote. Exemple le conducteur d'une voiture.
- Modelisez le diagramme de Classe UML de la Voiture
    - Avec un heritage
    - Avec une composition
    - Avec une agregation
    - Avec une association
    - Pour les trois associations n'oubliez pas de définir les cardinalités.