# Semaine 09

## Objectifs
* AJAX : 
  * Découverte de l'asynchrone
  * Retour sur les callbacks
  * Requeter une API distante
  * Comprendre le "Client - Serveur"
  * Le JSON (AJAJ)

***

## Lundi 

## Mardi ( Objectif: La notion d'asynchrone, le JSON, AJAX )

* Stand up meeting

*  Exercice 1 : 
   - Faire une requête AJAX (API sur le pc formateur) avec Jquery pour récupérer le fichier JSON.
   - Si erreur, afficher un message pour prévenir l'utilisateur (interdiction des alert, prompt...), manipuler le DOM pour l'afficher.
   - Si réussite, afficher les informations récupéré.

*  Exercice 2 : 
   - Créer un bouton 'envoyer' dans votre page HTML.
   - Rajouter un événement click sur votre bouton (JS).
   - En callback de cette événement : 
     * Envoyer une requete AJAX (Jquery) en POST  (API sur le pc formateur) qui envoie comme data un objet 
       comme celui-ci : {nom:'mon-nom', prenom:'mon-prenom', content:"une phrase vous concernant"}.
     * Afficher un preloader dans votre page html.
   - En réponse de votre requête retirer le preloader de votre page html et grace à une requête AJAX 
     en GET et le paramètre "name" contenant le "nom+prenom" d'un de vos camarade, récupérer et afficher
     le contenue de la clé "content" obtenue dans l'objet reçu en réponse.

* Exercice 3 : 
  - **Pas de step pour cette exercice, a vous de jouer**.
  - Utiliser l'API [OpenWatherMap](https://openweathermap.org/api) pour afficher la météo de Carcassonne sur 
  les trois prochain jours.
   





## Mercredi 

## Jeudi 


## Vendredi

