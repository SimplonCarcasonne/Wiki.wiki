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
- Projet d'évaluation
    
## Jeudi
- Projet d'évaluation

## Vendredi
- Projet d'évaluation



	

	
	


