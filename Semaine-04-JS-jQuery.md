# Semaine 04

## Objectifs
* Savoir réaliser un programme "complet" en Js
* Etre plus à l'aise avec le langage Javascript


## Introduction
* [:tv: GOOOOOOO](https://www.youtube.com/watch?v=kOkQ4T5WO9E)
* [ CodeCamp: Git & GitHub ](https://www.youtube.com/playlist?list=PLWKjhJtqVAbkFiqHnNaxpOPhh9tSWMXIF)
* [ CodeCamp: Networks ](https://www.youtube.com/playlist?list=PLWKjhJtqVAblzbwhT83fRh5nNSHqywxrw)
* [ CodeCamp: Computer Science and Software Engineering](https://www.youtube.com/playlist?list=PLWKjhJtqVAbmfoj2Th9fvxhHIeqFO7wOy)
* [Un distributeur en CSS](http://codepen.io/Lewitje/full/GjqbbA/)

***

## Lundi
* Récap basics JS
    + var
    + les types de base (string, number, boolean)
    + null, undefined
    + tableau
    + objets
    + function & return
* structures de controle (the good parts) :
    + expressions logiques (égalité, comparaison, différence)
    + if else
    + for
* misc :
    + debugger
* Exercices
	* FizzBuzz
	* [cli-calculator](https://github.com/SimplonTlse02/Exercices-Js/tree/master/calculatrice)


***

## Mardi
* Suite des exercices
* Découverte de jQuery
* Exercice
	* Calculatrice avancée
* Remarques
	* indenter votre code
	* faire des fonctions indépendantes et réutilisables
	* écrire le problème et les sous-problèmes en français, et le traduire ensuite en Js


***

## Mercredi
* Livecoding avec la console du navigateur
* Les types en Js

``` javascript
// Dans l'adresse du navigateur tapez about:blank
// Ouvrir la console dév.
var a = "hello";
a;

typeof a;

var b;
typeof b;

var c = function(){};
typeof c;
typeof c();

var d = function(){return 1;};
typeof d;
typeof d();

var e = function(){return "hello";}
typeof e();

typeof 1;
typeof "1";

1 === "1"
1 == "1"

```
* La coercission
``` javascript
/*
Dans un nouveau fichier pareil.js
créer une fonction qui prend deux arguments, et qui
console.log("le type est le meme") si le type 
des deux variable est similaires 
*/
if(parseInt("32", 10) === 32) {}
if("32" == 32) {}

// correction
function pareil(a, b) {
    if (typeof a === typeof b) {
        console.log('le type est le meme')
    } else {
        console.log('le type est different')
    }
}

pareil(2, 3); // le type est le meme
pareil(2,"2"); // le type est différent

```

* Exercice [Calculatrice Html+Js](https://github.com/SimplonTlse02/Exercices-Js/tree/master/calculatrice/projetHtml)

***

## Jeudi
* jquery, pourquoi ?
* event loop 101
    + listener
* this
* callback
    * [introduction](https://github.com/SimplonTlse02/Exercices-Js/blob/master/callbacks/callback.html)
* Les data attributes
* Exercice Boutons et Pandas
    * Cliquer sur un bouton et afficher le type et la tendance correspondants
    * [Github](https://github.com/SimplonTlse02/Exercices-Js/blob/master/callbacks/panda.html)
* Exercice Animals switcher
    * [jq-switcher](https://github.com/SimplonTlse02/jq-switcher
* Exercice Form Capture
    * [jq-greetings](https://github.com/SimplonTlse02/jq-greetings)
* Exercice [Nombre mystère](https://github.com/SimplonTlse02/Exercices-Js/tree/master/nombreMystere)

***

## Vendredi
* Exercice 4/4 Clicker
    * [4/4 Clicker](https://github.com/SimplonTlse02/jq-quatrequartclicker)
* Exercice Color Pairing
    * [Color Pairing](https://github.com/SimplonTlse02/jq-color-pairing)


***

## Exploration
Des liens ou des sujets à explorer