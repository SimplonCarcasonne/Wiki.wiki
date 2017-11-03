## Objectifs
- POO: Polymorphisme

***

## Lundi
Pont

## Mardi
Pont

## Mercredi
Ferié

## Jeudi
### Exercice1: Le Polymorphisme ou Redéfinission de méthode
1. Ajouter les méthodes publiques suivante à la classe Voiture
  - demarerMoteur()
  - eteindreMoteur()
  - passerVitesse(numéroVitesse)
  - debrayer()
  - embrayer()
2. Ajouter la methode publique suivante à la classe Velo
  - pedaler()
3. Testez vos méthodes
  - Pour chaque méthode des deux classes filles faire un affichage de ce qu'elles font: exemple echo "J'embraiye" pour embrayer.
  - Instancier une Voiture et un Vélo puis utiliser les méthodes pour voir leur bon fonctionnement.
4. Création d'une méthode abstraite dans la classe mère
  - Chercher qu'est-ce qu'une méthode abstraite. A quoi cela oblige les classes qui héritent d'une classe mère contenant une méthode abstraite?
  - Dans la classe Vehicule définissez la méthode abstraite avancer()
  - Essayer d'instancier une classe fille, que se passe-t-il?
5. Implémenter une méthode abstraite
  - Redéfinissez la methode avancer() dans les classes filles avec leurs implémentations propres ( On ne fait pas avancer de la même manière une voiture et un vélo)
  - Essayer maintenant d'instancier une Voiture et un Vélo et utiliser leur méthode avancer();
  - Faite un tableau qui contient 5 véhicules ( par exemple trois vélos et deux voitures) puis parcourez ce tableau de Véhicule en faisant avancer chaque item. Ce dernier exemple illustre bien la notion de Polymorphisme ( qui veut dire en Latin: Poly=Plusieurs et Morphisme=Forme). Vous venez de traiter ( faire avancer ) les items d'un tableau de Véhicule qui ont plusieurs forme: Vélo ou Voiture et chaque Véhicule réagit différement suivant qu'il est une Voiture ou un Vélo.

### Exercice2:
1. Un nouveau modèle d'héritage
  - Soit les classes Chat et Chien qui héritent d'une classe Animal. On veut un attribut nom et on veut voir apparaitre la methode parler() qui affichera Miaou pour le chat et Ouaf pour le chien.
  - Faire le Diagramme de classe en UML
  - Faire la définission de ces classes en PHP
    - Rappel: un fichier par classe
    - Vous ferez le constructeur qui permet de setter le nom
    - Enfin les methodes parler()
  - Testez en instanciant des objets et en appelant la methode.
2. Une collection d'objets
  - Imaginez maintenant une nouvelle classe Animalerie qui accueillera des chiens et des chats.
  - Concevez en UML cette nouvelle classe avec les attributs et méthodes qui vous semblent utiles.
  - Appelez le formateur avant de passer à l'implémentation.



## Vendredi
### Live coding
- Réalisation de l'Animalerie en live coding

### Présentation des différents types d'association:
- Composition: L'objet composant fait parti uniquement de l'objet hote et est lié à son cycle de vie. Exemple: le Chassis d'une Voiture
- Agregation: L'objet agrégé fait parti de l'objet hote mais peut faire parti d'autres hotes, il n'est pas lié au cycle de vie de l'objet hote. Exemple les roues d'une voiture.
- Association: L'objet associé ne fait pas parti à proprement parler de l'objet hote mais entretien une relation avec lui, il n'est pas non plus lié au cycle de vie de l'objet hote. Exemple le conducteur d'une voiture.

### Action 1: Faites le diagramme de Classe UML de la Voiture
- Avec un heritage
- Avec une composition
- Avec une agregation
- Avec une association
- Pour les trois associations n'oubliez pas de définir les cardinalités.

### Action 2: Requete HTTP et cycle de vie d'un objet
- le Constructeur et le Destructeur
  - Le Constructeur __construct() est appelé automatiquement lorsque vous instanciez un objet: obj = new MyObjet();
  - Le Destructeur __destruct() est appelé automatiquement lorsque l'objet est détruit: unset(obj);
- Le Cycle de vie d'un objet
  - Afin de visualiser le cycle de Vie de l'objet mettez un echo "Construction de l'objet" dans le __construct() et echo "Destruction de l'objet" dans le __destruct().
  - Dans l'index.php ( ou le lieu ou vous allez utiliser la classe) faites une instanciation suivi d'une destruction ( avec la fonction unset(obj) ). Répetez ces deux opérations une fois. Regardez le résultat.
  - Maintenant commentez les deux lignes unset et regardez le résultat. Donnez une explication.



