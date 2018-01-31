## Objectifs
- Projet d'évaluation des compétences en vue de la certification "Développeur Logiciel"
	- 5 Compétences évaluées ( sur 9 ):
		- C1: Maquetter une application
		- C2: Concevoir une base de données
		- C3: Mettre en place une base de données
		- C4: Développer une interface utilisateur ( Frontend et Backend ))
		- C9: Utiliser l’anglais dans son activité professionnelle en informatique

***

## Lundi
- Révisions Conception de base de données Merise: 
	- MCD ( Modèle conceptuel de données): 
		- modèle entité association 
		- avec cardinalités
	- MLD ( Modèle logique de données ): 
		- On transforme les associations nn en entité 
		- Il n'y a plus de cardinalités mais des flèches qui montre quelle entité pointe vers quelle entité ( autrement dit quelle entité possède la clef étrangère)
	- MPD ( Modèle physique de données):
		- On représente les tables avec leur nom réel
			- L'entité "Utilisateur" devient uti_utilisateur
			- L'entité "Habite" qui relie Utilisateur et Adresse devient nua_nn_uti_adr
		- On garde les flèches du MLD
- Exercices
	- [Exercices avec corrigés](http://pise.info/modelisation/enonces.htm)
		- Faire les exercices 1, 2, 3, 4, 5, 6
		- Conseil: Utiliser une feuille de papier et un crayon

## Mardi
### Préparation évaluation: Projet ReportingTaxi

- Problématique:
	- Un chauffeur de taxi fait des courses pour ses passagers d'une adresse de départ à une adresse d'arrivée.
	- Le ou les passagers participants à une course doivent pouvoir être identifié (nom, prénom) 

- Besoin:
	- Pouvoir saisir les Chauffeurs ( nom, prenom ), les Passagers ( nom, prenom ), les Adresses ( rue, ville) et les Courses ( distance ) depuis une adresse admin/
	- Afficher un reporting qui permet de voir toutes les courses qu'a effectué un chauffeur avec l'adresse de départ, l'adresse d'arrivée et la distance


1. Modélisation de la base de données ( Voir révision du Lundi ci-dessus )
	- MCD
	- MLD
	- MPD
2. Maquetter l'application
	- Interface de reporting
		- Zone de filtrage du Chauffeur de taxi
		- Tableau de résultat
			- Entête du tableau: Chauffeur, Id course, Lieu de départ, Lieu d'arrivée, Distance
			- Les données du tableau
3. Développement avec framework
	- Créer projet
	- Faire le modèle
		- Créer entités
		- Renommer les tables
		- Définir les relations
		- Générer la base de données
	- Générer l'espace admin
	- Constituer un jeu de données de test ( soit en utilisant l'interface admin soit en faisant des requêtes SQL )
	- Faire l'interface de reporting
	
## Mercredi
### Projet de pré-évaluation (suite)
- [Voici un exemple de réalisation du reportingTaxi](https://github.com/SimplonCarcasonne/reportingTaxi/)
    
## Jeudi
### Projet d'évaluation
- Projet d'évaluation des compétences en vue de la certification "Développeur Logiciel"
	- 5 Compétences évaluées ( sur 9 ):
		- C1: Maquetter une application
		- C2: Concevoir une base de données
		- C3: Mettre en place une base de données
		- C4: Développer une interface utilisateur ( Frontend et Backend ))
		- C9: Utiliser l’anglais dans son activité professionnelle en informatique
		


- Expression du besoin client
	- Nous sommes l'agence immobilière CarcassonneImmo
	- Nous avons besoin d'un systeme qui nous permette de mettre en ligne différent types d'annonces qui seront consultées librement par nos clients.
	- Le backoffice
		- C'est l'espace d'administration accessible uniquement par les employés de CarcassonneImmo pour la gestion des annonces de leur clients.
		- Accessible depuis carcassonneimmo.com/admin
		- Un system d'identification Login/Password devra être mis en place
		- Permet l'ajout, la modification, la consultation et la suppression des annonces, des clients et des administrateurs
			- Les clients sont les personnes qui donnent en gestion pour vente ou location un ou des biens immobiliers. Un client a un prenom, un nom et un téléphone.
			- Un admininistrateur est la personne qui saisie les annonces de ses clients, il a un prenom, nom, téléphone
			- Une annonce contient un titre, une photo, un nombre de pièces, un prix, le nom et le téléphone du propriétaire, le type d'annonce
			- Le type d'annonce peut-être Vente ou Location ( mais d'autres types doivent pouvoir être ajouté dans le futur )
	- Le frontoffice
		- C'est l'espace qui sera accessible à tous sans connexion.
		- Accessible depuis carcassonneimmo.com pour la page d'accueil
		- Page d'affichage du Listing d'annonces
			- Url: carcassonneimmo.com/annonces pour le listing
			- Il contient un formulaire de recherche:
				- Une zone de saisie libre qui cherchera dans le titre
				- Une Liste déroulante pour filtrer sur le type d'annonce
			- Informaions à afficher dans le listing: titre, prix, nombre de pièce
			- Lorsqu'on clic sur le titre on affiche la page d'annonce ( ci-dessous )
		- Page d'affichage d'une annonce
			- Url: carcassonneimmo.com/annonce/1 ( exemple pour l'annonce d'idientifiant 1 )
			- Une page descriptive de l'annonce avec titre, prix, nombre de pièce, photo et description
	
	
- Consigne pour l'exercice:
	- Faire l'exercice seul:
		- En utilisant vos ressources ( tout ce qui est demandé a été vue durant la formation )
		- En utilisant tout types de ressources sur le web 
		- Si vous avez une question ou un blocage faire appel au formateur
	- Réaliser une spécification technique qui contiendra:
		- Les 2 wireframes du Front office: listing_annonces et annonce
		- La conception de la base de données:
			- Un MCD: entités, associations, cardinalités 
			- Un MPD: représentation des tables avec leur noms réels et le noms des champs réels avec clefs primaires et étrangères
		- Une courte explication de la technologie que vous allez utiliser ( Symfony ) et pourquoi ce choix est le plus judicieux.
		- Fournir l'adresse github de votre projet
	- Réaliser le développement
		- Créer un projet Github que vous utiliserez durant tout votre développement, 
			- Pensez à faire un commit avec un message clair à chaque étape significative de votre projet
			- Vous mettrez un fichier README.md dans lequel vous mettrez une description en anglais du projet réalisé ( de 80 à 100 mots )
		- Utiliser Symfony comme framework PHP
			- Utiliser les générateurs symfony quand vous pensez que c'est approprié
				- Création de la base de données à partir des entités
				- Création d'un CRUD pour l'espace admin
			- Utiliser les bundles appropriés ( si vous le connaissez car vous n'aurez pas le temps de faire des tests d'intégration )
		- Utilisez Bootstrap comme framework CSS
			- Uniquement pour les deux interfaces du frontoffice ( listing d'annonce et annonce )
		- Vous fournirez un jeu de données ( dataset ) pour toutes les tables de la base de données
			- soit sous forme d'un fichier SQL
			- soit en utilisant le bundle DoctrineFixturesBundle
			
			



## Vendredi
- Projet d'évaluation



	

	
	


