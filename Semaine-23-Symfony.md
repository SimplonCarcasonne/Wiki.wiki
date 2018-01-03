## Objectifs
- Symfony
  - Pratique pour création d'un projet fonctionnel de A à Z

***

## Lundi
- Définition du projet de gestion d'une pizzeria

## Mardi
1. Diagramme de classe
	- User ( firstName, lastName, phoneNumber, address, zipCode )
	- Purchase ( date, totalPrice )
	- Product ( name, price )
	- Ingredient ( name, stockPrice )

2. Générer entités User et Purchase puis les tables correspondantes
	- Utiliser le générateur symfony doctrine:generate:entity
	- Paramétrer le lien d'association one to many en mode bidirectionnel en vous inspirant de la [documentation symfony](https://symfony.com/doc/3.3/doctrine/associations.html)
	- Utiliser les annotations pour renommer les noms des tables et colonnes
		- pour User: usr_... 
		- pour Purchase: pur_... 
		- Remarque: pour les id nommer les usr_oid et pur_oid
	- Générer les tables correspondantes doctrine:schema:update
	- Vérifier dans mysql la bonne création des tables
	
## Mercredi
3. Génération automatique du CRUD ( Creation, Read, Update, Delete ) pour faire un espace d'administration
	- Utiliser la commande: doctrine:generate:crud (qui prend en parametre l'entité)
	- Lorsque l'invite de commande vous proposera une route préfixez cette route par admin/
		- admin/user
		- admin/purchase
	- Verifiez toutes les routes qui ont été générées pour le CRUD: bin/console debug:router
	- Testez ces routes dans votre navigateur: 
		- pour la création d'entités Utilisateur puis Purchase
		- pour la visualisation
		- pour l'edition
		- pour la suppression
	- Regardez les fichiers controleurs et vues qui ont été générés par ces commandes
	- Quelques considérations:
		- Le fait d'avoir préfixé par admin vous rappelera que toutes les routes qui commencent par admin ont été générées et ne doivent être accessible que pour un profil admin.
		- Le générateur crud doit être utilisé précautioneusement, tous les projets n'en n'on pas forcément besoin, cela reste intéressant pour faire des tests d'utilisation.
		
4. Générer l'entité Product puis la table correspondante
	- Paramétrer le lien "many to many" en mode unidirectionnel en vous inspirant de la [doc doctrine](http://docs.doctrine-project.org/projects/doctrine-orm/en/latest/reference/association-mapping.html)
	- Générer la table correspondante et constatez la génération automatique de la table d'association qui fait le lien entre Purchase et Product.
  - renommer la table d'association générée en npp_nn_pur_pro
    - la première ligne indique qu'on est sur une table nn
    - le premier p pour purchase
    - le deuxieme p pour product
    - _nn_ pour visualiser qu'il s'agit d'une table nn
    - pur pour purchase
    - pro pour product
    
## Jeudi
- Avant de passer au point 4 sur le projet principal, faire un projet sand box ( bac à sable ) que vous appelez sb_m2m (sand box many to many)
- Créez une entité Purchase et une entité Product
- Faire l'association en many to many en vous inspirant de la [doc doctrine](http://docs.doctrine-project.org/projects/doctrine-orm/en/latest/reference/association-mapping.html)
- Générer les tables correspondante: normalement une table d'association va apparaitre en plus des table Purchase et Product, cette table permet d'établir le lien entre la commande ( Purchase ) et tous les produits de la commande ( Product )
- Symfony est suffisament intelligent pour savoir qu'il faut créer cette table d'association mais dans notre cas nous souhaitons maintenant ajouter une quantité associé au produit. 
	- Hors comme la table a été généré sans entité nous n'avons pas la main pour ajouter la propriété quantité. 
	- La solution qui est indiquée dans la doc est:
		- Créer nous même l'entité d'association PurchaseProduct avec une propriété quantité
		- Faire Une liaison one to many bidirectionelle entre Purchase et PurchaseProduct
		- Faire Une liaison many to one unidirectionelle entre PurchaseProduct et Product
- Générer les tables puis tester en faisant un crud
	- Générer le crud pour chaque entité
	- Testez et n'oubliez pas les 2 erreurs courantes:
		- Absence de getteurs/setteurs: correction en lancant la commande doctrine:generate:entities sur les entités concernées.
		- Absence de convertisseur string sur les classes: correction en ajoutant la fonction __toString() sur les entités concernées.

## Vendredi
- Finaliser le modèle de l'application pizza
	- Entités et relations
	- Tables associées
- Découverte 1: Intégration et utilisation du [Bundle de gestion des fixtures](https://symfony.com/doc/master/bundles/DoctrineFixturesBundle/index.html)
	- Installation du bundle
	- Création des jeux de données
- Découverte 2: Intégration du FosUserBundle au projet pizza avec:
	- modification des noms de colones de la fosuser table pour s'adapter à notre norme: exemple à adapter et compléter:
	``` php
	/**
	* @ORM\Entity
	* @ORM\Table(name="uti_utilisateur")
	*
	* @ORM\AttributeOverrides({
	*      @ORM\AttributeOverride(name="id",
	*          column=@ORM\Column(
	*              name     = "uti_oid",
	*              type     = "integer"
	*          )
	*      ),
	*      @ORM\AttributeOverride(name="username",
	*          column=@ORM\Column(
	*              name     = "uti_username"
	*          )
	*      ),
	*      @ORM\AttributeOverride(name="usernameCanonical",
	*          column=@ORM\Column(
	*              name     = "uti_username_canonical"
	*          )
	*      ),
	* ...
	*/
	class User extends BaseUser
	{
		...
	}
	```
	- Comment mettre en place un role administrateur qui seul à accès aux routes admin/ .
	

	
	


