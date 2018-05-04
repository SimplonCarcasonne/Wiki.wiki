## C1: Maquetter une application
### Les écrans
- wireframe
	- Définition: Représentation graphique d'une interface avec des dessins
- mock-up
	- Définition: Représentation graphique exact, telle que voulue en réel, inclus la charte graphique
### Le fonctionnel
- Vous pouvez utiliser ou inventer tout types de représentations graphiques ou diagrammes pour décrire le fonctionnement de votre application avec l'enchainement des écrans.
	
## C2: Concevoir une base de données
### Merise ( ou modèle Entité-Association )
- MCD ( Modèle Conceptuel de Données )
	- Entité ( Utilisateur, Adresse ... )
	- Association ( Situer )
	- Cardinalités ( One To Many, Many To Many ... )
- MPD ( Modèle Physique de Données )
	- Exemple de normalisation de tables d'entité: uti_utilisateur , adr_adresse
	- Exemple de normalisation de table d'association (ou table NN): nua_nn_uti_adr
### UML ( Unified Modeling Language )
- Diagramme de classe 
	- On peut représenter les tables sous forme de classe 
	- C'est une alternative à Merise ( Modèle Entité Association )
		
## C3: Mettre en place une base de données
### Connaissance des outils d'accès à la base
- Client ligne de commande
- Client Web: phpMyAdmin
- Application: ex: Workbench
### Créer une base de donnée en SQL ou avec un outil graphique
- Savoir Installer mysql
- Créer une base
- Créer une table avec ses champs
- Gérer l'intégrité avec les contraintes
	- Clef primaire ( assure l'unicité )
	- Clef étrangère ( assure l'intégrité référentielle )
### Questions/Réponses sur la base de données
- Quelle sont les quatres types de requetes SQL que l'on peut faire sur les données?
	- INSERT, SELECT, UPDATE, DELETE
- Quelles sont les trois types de requetes SQL pour la gestion de la structure de la base de données?
	- CREATE, ALTER, DROP
- Qu'appelle t-on une fonction d'agrégation, citez des exemples?
	- Une fonction d'agrégation permet de donner un résultat agrégé fruit d'un calcul sur plusieurs lignes.
	- Exemples de fonctions d'agrégations: SUM, MIN, AVG, COUNT
	- Exemple de requête d'agrégation qui donne pour chaque rubrique le nombre de produit, le prix moyen, maxi et mini:
	``` sql
	SELECT 
	rub.rub_libelle, 
	COUNT(*) as "Nombre de produit", 
	AVG(pro.pro_prix) as "Prix moyen",
	MAX(pro.pro_prix) as "Prix maxi",
	MIN(pro.pro_prix) as "Prix mini"
	FROM
	pro_produit pro,
	rub_rubrique rub
	WHERE
	pro.rub_oid = rub.rub_oid
	GROUP BY
	rub.rub_libelle
	```
- Quelle clause permet la mise en oeuvre d'une agrégation ( regroupement ) en SQL?
	- GROUP BY
	- Cette clause permet de définir sur quelle(s) colonne(s) on souhaite établir l'agrégation.
- A quoi sert un index?
	- A accéder directement à l'élément recherché. Evite le FULL SCAN...
- Sur quelle colonne l'index est-il créé automatiquement?
	- Sur la clef primaire
- Quand faut il ajouter des index sur d'autres colonnes que la clef primaire?
	- Pour optimiser le temps de recherche dés lors que la colonne est souvent utilisée en critère de recherche
- Qu'est ce qu'une contrainte et qu'est-ce qu'elle permet?
	- Une contrainte n’est autre qu’une règle impérative ne devant en aucun cas être violée
	- Les contraintes permetent d'assurer l'intégrité de la base de données
- Que font les contraintes suivantes: 
	- NOT NULL : Signifie que la colonne doit obligatoirement contenir une valeur
	- UNIQUE: Signifie qu'il ne doit pas y avoir deux valeurs identiques, NULL n'est pas pris en compte par cette contrainte
	- PRIMARY KEY 
		- La colonne est à la fois UNIQUE et NOT NULL et bénéficie de la création d'un index. 
		- La Clef primaire sert à identifier de manière unique et rapide une ligne.
- Qu'est-ce que l'intégrité référentielle?
	- L'intégrité référentielle sert à empêcher la suppression d'une ligne d'une table si celle-ci est référencée dans une autre table. 
	- Exemple: Je ne peux pas supprimer un utilisateur si celui ci est référencé dans la table commande car la commande se retrouverait à référencer un utilisateur qui n'existe plus.
- Par quelles contraintes assurent t-on l'intégrité référentielle?
	- Grace à la contrainte FOREIGN KEY qui permet de définir qu'une colonne fait référence à une PRIMARY KEY d'une autre table
- Que se passe t-il si j'essaie de supprimer une ligne qui est référencée par une autre ligne?
	- Le SGBD va bloquer la suppression et générer une Exception
- Comment faire pour supprimer une ligne si celle-ci est référencée par une ou plusieurs autres lignes?
	- Il faut d'abord supprimer les lignes qui dépendent ( ou référencent ) la ligne que l'on veut supprimer au départ.
	- Exemple: Si je veux supprimer un utilisateur et que celui-ci est référencé par plusieurs commandes, je dois d'abord supprimer toute les commande qui référence cet utilisateur avant de pouvoir supprimer l'utilisateur.
- Y a t-il un mécanisme qui permet de supprimer automatiquement toutes les dépendances à une entité?
	- Oui ON DELETE CASCADE permet la suppression des dépendances en cascade.
	- exemple de déclaration dans la table com_commande: FOREIGN KEY (usr_oid) REFERENCES usr_user (usr_oid) ON DELETE CASCADE
- Qu'est-ce qu'une transaction?
	- Une transaction permet de s'assurer qu'un traitement ( composé de plusieurs requêtes de modification) a soit été exécuté totalement soit pas du tout.
	- Exemple typique: Une transaction financière.
		- Le traitement d'une transaction financière est au moins composé de deux requêtes: le débit du compte à débiter et le credit du compte à créditer
		- Imaginez qu'une transaction soit lancé et que le débit soit bien effectué puis à cause d'une panne de courrant le crédit n'a pas été effectué. L'approche transactionnelle permet de s'assurer que cela n'arrive pas.
		- Une transaction oblige la vérification que toute les requêtes aient bien été effectuées avant de la valider. Si une seule est en échec alors tout est annulé.
		
## C4: Développer une interface utilisateur ( Frontend et Backend ) 
### En respectant les spécifications: les maquettes et le fonctionnel
### En suivant les bonnes pratiques de développement
- Conception et POO
- Règles de nommage dépendent
	- du langage ou framework utilisé
		- Exemple pour Symfony: https://symfony.com/doc/current/contributing/code/standards.html
	- des regles définies par l'entreprise ( si non définies vous pouvez proposer d'en définir vous même )
		- choix du langage: Français ou Anglais
		- choisir ou définir un standard de nommage, pour le code, pour les bases de données, pour les api...
### En documentant votre code
### En fournissant un jeu d'essaie (dataset) fonctionnel complet
- Sous la forme d'un script SQL à jouer après la création de la base
- Si vous êtes sous symfony en utilisant DoctrineFixturesBundle
### En fournissant des documents:
- Pour la mise en production
- Manuel utilisateur
### Les langages et framework Frontend
- HTML
- CSS
- Framework CSS: Bootstrap
- Javascript
- Librairie Javascript: JQuery
### Les langages et framework Backend
- PHP
- Framework PHP: Symfony, Laravel
- Base de données
	- ORM: Doctrine, DQL
	- SQL via PDO si on n'utilise pas d'ORM
- Template Engine ( Moteur de template ): Twig
	
## C5: Développer des composants d'accès aux données ( Backend )
### Avec la Couche Modèle dans un framework MVC
- Repository avec les fonctions par défaut fournis par l'ORM
- Repository avec les fonctions que vous aurez définies grace au DQL ( Doctrine Query Language )
### Avec une API REST ( Service à usage externe, plusieurs application pourront y avoir accès )
- Définition:
	- API (Application Programming Interface): C'est l'interface qui permet d'accéder à une application par programmation. Les clients d'une API sont des programmes. A l'opposée les clients d'une interface graphique sont des humains.
	- REST (Representational State Transfert): Architecture de communication Client Serveur particulièrement adaptée pour le WEB.
- Types de requetes HTTP utilisé pour les API REST
	- POST: création d'une ressource
	- PUT: modification d'une ressource
	- GET: consultation d'une ressource
	- DELETE: suppression d'une ressource
- Bundle facilitant le travail dans Symfony ( Pour ceux qui veulent approfondir )
	- FOSRestBundle: Mise en place d'une API Rest dans les règles de l'Art
	- NelmioApiDocBundle: Génère automatiquement la doc et le formulaire de test de vos API
	- JMSSerializerBundle: Facultatif mais plus puissant que le serializer fourni par défaut par Symfony
		
## C6: Développer des pages web en lien avec une base de données
### Librairie d'accès au données: PDO, activation dans php.ini
### Ouvrir une connexion en php
### Créer une requête SQL avec parametres ( pour sécuriser et éviter les injections SQL)
- mysql_real_escape_string()
	- Permet d'échapper les caractères dangereux
	- Exemple: 
	``` php
	$email = mysql_real_escape_string($_POST['email']);
	``` 
- sprintf()
	- Permet de s'assurer du type de données passé en parametre ( chaine/number )
	- exemple: 
	``` php
	$sql = sprintf("select * from uti_utilisateur where uti_email = '%s' and uti_pwd = '%s'", $email, $password);
	```
	``` php
	$sql = sprintf("select * from uti_utilisateur where uti_oid = %d", $uti_oid );
	``` 
- requetes préparées
		- Une autre alternative moins utilisé que vous pouvez regarder.
		
### Parcourir un résultat de requête en PHP et l'afficher dans un tableau HTML

### CRUD
- Create: Formulaire de création d'une ligne
- Read: Lecture d'une ou plusieurs lignes
- Update: Mise à jour d'une ligne
- Delete: Suppression d'une ligne

### Faire un formulaire pour envoyer des données au serveur
- Les Deux états d'un Formulaire
	- Première Consultation
	- Formulaire soumis ( qui elle même peut se décliner en deux états )
		- Données soumises valide ( dans quel cas on met un message de succès ou on redirige vers une page de succès )
		- Données soumises non valide ( dans quel cas on décris quelles données ne sont pas valide et pourquoi )
			
## C7: Mettre en œuvre une solution de gestion de contenu ou e-commerce
- Savoir mettre en place un CMS ( Content Management System )
- Téléchargement
- Installation
- Parametrage
- Ajout de modules ( Addons, Plugins )
- (ou) Avec un framework MVC, Symfony par exemple, en utilisant un bundle ( pour ne pas réinventer la roue )

## C8: Développer une application simple de mobilité numérique
- Site responsive
	- En utilisant les grilles et les classes Bootstrap
	- Ou En utilisant les mediaqueries
	
## C9: Utiliser l’anglais dans son activité professionnelle en informatique
- Ecrit
- Oral
- Connaitre le language technique ( 
	
## Compétences Bonnes Pratiques ( Best Practice ) d'ingéniérie
### Avantages d'un Framework MVC ( Symfony par exemple )
- Un code clair et évolutif: Grace au modèle MVC qui sépare les fonctions principales en trois couches
	- Modèle: S'occupe de tout ce qui se rapproche de la base de données: entité, repository, SQL ou DQL. Inclus aussi les formulaires et les services métiers.
	- Vue: S'occupe de tout ce qui est lié à l'affichage: Layout, Template, HTML, CSS, Twig
	- Controleur: C'est le Chef d'orchestre, on y accède par la route qui y est associé. Lui s'occupe d'intérroger  le Modèle et de transmettre les données à la Vue puis renvoyer une réponse.
- Travail en équipe: Chaque développeur qui connait le framework peut être très vite opérationnel car l'organisation est uniforme
- La réutilisabilité: Grace au système de Bundle qui permet de partager et réutiliser des composants externes
- Gain de productivité: Le framework fourni une boite à outils avec beaucoup de fonctionalités, ainsi "on ne réinvente pas la roue".

### Le Versionning ( Git et Github )
- Sécurise la sauvegarde les étapes de développement
- Permet de partager son code avec d'autres
- Permet un travail sécurisé en équipe grace au systeme de merge et la gestion des conflits
- Permet de déployer son travail en production

### Tests unitaires ( phpunit )
- Un test unitaire est un test automatisé d'une fonctionalité de votre application.
- Ces tests doivent être joué ( exécuté ) automatiquement avant chaque mise en production pour s'assurer que les évolutions réalisées n'ont pas engendré de regression sur les anciennes fonctionnalités
- Les tests unitaires devraient être obligatoire dés que l'application atteind une certaine taille.
- On estime qu'une bonne couverture de code par les tests unitaires est de l'ordre de 80% de code couvert.
- On estime que les tests unitaires consomme 20% du temps de développement ( temps à prévoir quand on fait une estimation)
- L'idéal quand on peut se le permettre est de travailler en TDD ( Test Driven Development ) ou Développment piloté par les tests. Dans ce cas on écrit les tests avant de commencer le développement.

### POO
- Les Bases
	- Classe 
		- Définition: C'est une usine qui permet de créer des objets selon la définition qu'elle contient
		- Une classe défini:
			- des attributs ( ou propriétés ): variables qui contiennnent les données de l'objet
			- des méthodes: fonctions qui définissent les comportements de l'objet
	- Objet: Un objet est une instance de classe
	- Visibilité des propriétés et méthodes
		- public: Accessible à l'intérieur et à l'exterieur de l'objet
		- protected: Accessible à l'intérieur de la classe et des classes filles mais pas à l'exterieur
		- private: Accessible uniquement à l'intérieur de la classe mais pas dans les classes filles ni à l'extérieur
	- Methodes et attributs de classe
		- Permet de définir des attributs et méthodes utilisé par l'usine et qui existent hors instanciation.
		- Déclaration avec static pour les attributs et methodes
			- Exemple
				- attribut: static nbInstance; //Contient le nombre d'instance créés
				- methode: static function getInstance(); //Dans le singleton cette methode renvoie l'instance unique et la crée s'il elle n'existe pas.
		- Déclaration avec const pour les constantes
			- Exemple: const VOLUME_RESERVOIR = 60; //Défini le volume du reservoir de la voiture
		- Accès avec opérateur de résolution de portée
			- A l'intérieur de la classe:
				- self::
				- parent::
				- NomClasse::
			- A l'extérieur de la classe
				- NomClasse::	
	- Des méthodes particulières de la POO ( appelées methodes magiques en PHP )
		- Le Constructeur ( __construct() )
		- Le Destructeur ( __destruct() )
		- Cast l'objet en string ( __tostring() )
		- les autres méthodes magiques: __get(), __set(), sleep(), wakeup()
	- Les 3 grands principes de la POO
		- Encapsulation
			- Définition: Permet de masquer (private, protected) des propriétés et méthodes pour assurer l'intégrité de l'objet
			- On met généralement toutes les propriétés en private ou protected pour empécher d'y accéder directement et obliger à passer par des accesseurs ( getteur et setteurs )
		- Héritage
			- Définition: Le fait qu'une classe ( fille ) puisse hériter de toutes les propriétés et méthodes d'une classe ( mère ).
			- Remarque: en PHP une classe fille ne peut hériter que d'une seule classe mère ( contrairement au C++ ou l'héritage multiple existe ).
			- Exemple: les classes Voiture et Velo héritent de la classe Vehicule. On dit que Voiture est fille de Vehicule ou Vehicule est mère de Voiture.
		- Polymorphisme
			- Définition: une même méthode peut avoir un comportement différent en fonction de l’instance à la quelle est appliquée.
			- Redéfinition de méthode: On peut redéfinir une méthode de la classe mère dans la classe fille pour ajouter ou modifier du comportement.
			- Exemple: La méthode avancer de la classe abstraite Véhicule sera redéfinie de manière différente pour les classes filles Vélo ( pédaler ) et Voiture ( demarer, passerVitesse, accélerer )
	- Classes abstraites, méthodes abstraites
		- Une classe abstraite ne peut pas être instanciée directement, pour l'utiliser on doit en hériter
		- Exemple on ne peut pas instancier la classe Vehicule mais ses classes filles Voiture et Velo...
	- Les types d'associations ( du lien le plus fort au moins fort )
		- Composition: 
			- Definition: L'objet composant fait parti uniquement de l'objet hote et est lié à son cycle de vie. 
			- Exemple: le Chassis d'une Voiture ( Si l'on supprime l'objet voiture son chassis sera aussi supprimé )
			- Implémentation: Prévoir la destruction du Chassis dans le destructeur de la Voiture
			- UML: Un trait de liaison avec un losange plein du coté hote.
		- Aggregation: 
			- Definitin: L'objet agrégé fait parti de l'objet hote mais peut faire parti d'autres hotes, il n'est pas lié au cycle de vie de l'objet hote. 
			- Exemple: les roues d'une voiture. ( Si l'on supprime l'objet voiture on ne supprime pas pour autant ses roues qui peuvent être réutilisées par exemple )
			- UML: Un trait de liaison avec un losange vide du coté hote.
		- Association 
			- Definition: L'objet associé ne fait pas parti à proprement parler de l'objet hote mais entretien une relation avec lui, il n'est pas non plus lié au cycle de vie de l'objet hote. 
			- Exemple: le conducteur d'une voiture. ( Le lien avec la voiture est très faible, le conducteur ne fait pas parti de la voiture, mais il peut y etre associé temporairement )
			- UML: Un simple trait de liason entre l'hote qui accueil l'objet cible.
	- La gestion des erreurs: les exceptions
		- Lancer une exception: 
			throw new Exception("Vous faites une division par zero");
		- Bloc de récupération d'exception:
			try
			{ 
				//Code surveillé 
			} catch( Exception e) 
			{
				//Traitement de l'exception
			}
- Modélisation UML
	- Diagrammes de classes
	- Autres diagrammes
		- Il existe quantité d'autres diagrammes, lorsque vous devez modéliser une problématique vous pouvez chercher si un type de diagramme peut vous aider ou en inventer un
		- Voici quelque diagrammes connus: 
			- objet: sert à illustrer les classes complexes en utilisant des exemples d’instances.
			- de séquence: permet de décrire les différents scénarios d’utilisation du système. 
			- d'activité: représente le déroulement des actions, sans utiliser les objets.
			- de collaboration ( ou de communication): ermet de mettre en évidence les échanges de messages entre objets. 
		- Un lien de présentation: https://openclassrooms.com/courses/debutez-l-analyse-logicielle-avec-uml/les-differents-types-de-diagrammes
- Design patterns ( Pas vue en formation mais intéressant à approfondir, on peut vous questionner sur cela en entretien pro )
	- Définition: Solution éprouvée à un problème récurrent dans la conception d’applications orientées objet.
	- Quelques desin patterns qu'il est bon de connaitre pour ceux qui veulent approfondir:
		- Singleton: Permet de s'assurer que l'on ne puisse pas créer plus d'une instance d'une classe
		- Fabrique ( Factory ): Permet d'encapsuler l'instanciation d'objets
		- Observeur ( Observer ): Permet à un objet observable d'être observé par d'autres objets observateurs qui seront notifiés de tout changement d'état
		- Injection de dépendance: Permet d'injecter à la volé un service dans un objet
		- ...

## Compétence Méthodologie de gestion de projet
### Cycle en V
- Ancienne manière de faire très souvent encore en vigueur malgré les nombreuses limites
- Consiste à développer l'ensemble du projet sur un seul cycle qui peut durer jusqu'à plus d'un an
- La première bare descendante du V est constituées des étapes de production: 
	- Expression du besoin
	- Spécifications fonctionnelles
	- Spécifications techniques ( Architecture )
	- Codage
- La deuxième bare montante du V est constituées des étapes de validation:
	- Tests unitaires
	- Tests d'intégration
	- Tests fonctionnels
	- Mise en production et Recette ( tests par l'équipe métier )
### Agilité avec Scrum
- Le Sprint
	- En agilité on décompose toute la vie du projet en mini cycles ( le sprint )
	- Un sprint est toujours d'une durée fixe que l'on détermine au départ du projet ( entre une et deux semaines idéalement )
	- Chaque sprint comprends les phases d'architecture, de codage, de tests et de mise en production
	- On dit que chaque itération du sprint donne lieu à un incrément du logiciel ( le logiciel s'enrichie à chaque fois )
	- On dit que c'est une méthode itérative ( le sprint ) et incrémentale ( l'enrichissement des fonctions du logiciel )
- Le Backlog
	- Le backlog est un outil qui permet de savoir toutes les fonctionalités que l'on doit développer pendant un sprint
	- Le backlog contient trois colonnes: To do (A faire) , In progress ( En cours ), Done ( Terminé ) qui permet de voir à tout moment l'état du sprint
	- Au départ tous les tickets ( Petite fonctionnalité à réaliser) se trouve dans la colonne Todo et à la fin idéalement tout doit être dans Done
- Les Roles dans une équipe Scrum
	- Le Product Owner: Représente le client du Logiciel, c'est lui qui sait définir le besoin à travers des tickets et qui doit être disponible pour répondre aux questions des Developpeurs
	- Le Scrum Master: Membre de l'éqiupe de développement il a le rote supplémentaire de s'assurer que la méthodologie est bien mise en oeuvre, c'est lui qui doit débloquer toute situation
	- Les développeurs: C'est eux qui développent un après l'autre les tickets du backlog
- Les Réunions
	- Sprint planning: Plannification des tickets à réaliser pendnat le Sprint suivant en tenant compte des priorités établies par le Product Owner et par ce que les développeurs estiment réalisable dans le temps imparti
	- Daily meeting: Réunion rapide qui se fait debout et durant laquelle chaque développeur s'exprime sur ce qu'il à fait la veille, les points de blocages et ce qu'il fait aujourd'hui
	- Sprint Review: Réunion de fin de sprint pour présenter le résultat du Sprint
- Avantages de l'Agilité
	- Le fait de produire un incrément du logiciel testé et fonctionnel permet de faire une démo aux utilisateurs et d'avoir leur retour ( feedback )
	- Les feedback sont pris en compte pendant toute la vie du projet et permet de s'assurer que le logiciel colle au besoin, contrairement au vieux Cycle en V
	- Le fait que les utilisateurs testent à chaque fin de sprint les évolutions du nouveau produit permet une grande implication de leur part et produit de la satisfaction chez les développeurs
	- L'habitude constante d'estimer des tickets et la capacité de réalisation dans un sprint permet d'acquérir une grande finesse dans l'estimation de la vélocité d'une équipe scrum
	- L'Agilité oblige à une transparence permanente qui permet de débloquer très rapidement les problèmes
	- L'Agilité responsabilise l'équipe car chaque développeur à participé à l'estimation du temps pour chaque ticket
	
	

