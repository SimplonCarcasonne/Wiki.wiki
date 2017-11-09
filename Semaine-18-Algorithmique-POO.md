## Objectifs
- Algorithmique
- POO pratiquer

***

## Lundi
### Passage de paramètre par valeur et par reference avec le langage Javascript
1. Exemple de passage de parametre primitif (une string)
- Sans executer ce code javascript lisez-le et devinez la valeur qui sera affichée, nottez-la.
- Exécutez le code et vérifiez le résultat.
``` javascript
function test1(z)
{
   z = z + "suffixe";
}

var x = "démo";
test1(x);

console.log(x);
```

2. Exemple de passage de parametre de type tableau
- Sans executer ce code javascript lisez-le et devinez combien de valeurs contiendra le tableau x.
- Exécutez le code et vérifiez le résultat.
``` javascript
function test2(a)
{
   a.push("ajouté");
}

x = ["un", "deux", "trois"];
test2(x);

console.log(x);
```
3. Conclusion sur vos observations et définition
- Qu'est ce qu'un passage par valeur?
- Qu'est ce qu'un passage par reference?

4. Ecrivez un code pour tester le passage d'un parametre de type objet en javascript. La question est un objet passé en parametre est-il passé par valeur ou par réference?


### Passage de paramètre par valeur et par reference avec le langage PHP
1. Testez la même choses en PHP:
- Avec les types primitifs ( int, string)
- Avec un tableau
- Avec un objet

2. Conclusion en groupe
- Tableau de comparaison des passages par valeur/reference pour le javascript et PHP.
  - Javascript
    - Type élémentaires (int, string...) -> par valeur
    - Type tableau -> par reference
    - Type objet -> par reference
  - PHP
    - Types élémentaires (int, string...) -> par valeur
    - Type tableau -> par valeur
    - Type objet -> par reference
- Comment forcer le passage par reference en PHP
  - maFonction(&$param);

### Première session d'algorithmie
1. Notation algorithmique comparée au PHP
2. Faire une fonction de permutation
  - Montrer avec les cases mémoire dans lesquelles on met des postits.
  - Faire l'algorithme
3. Faire un algorithme de tri de tableau en Javascript



## Mardi
### Algo suite
1. Importance de l'algorithmique
  - Fondamentale dans le sens de gymnastique pour arriver à transposer l'intelligence humaine à un ordinateur.
  - Pour des chercheurs dans le sens d'algorithme compliqués pour résoudre des problématiques de performance
2. Raisons pour lesquelles on n'y arrive pas:
  - On se met trop la pression
    - Conséquences:
      - blocage
      - perte de confiance
    - Soyez concentré mais pas stressé
  - Regard des autres, on entend que des personnes on déja terminés
    - Conséquences:
      - Déconcentration
      - Sentiment d'être largé par rapport aux autres.
    - Rester cool même si vous êtes toujour sur un brouillon avec pleins d'erreur au bout d'une heure, c'est en faisant des expériences que vous allez acquérir le déclic.
    - Les autres vont plus vite car ils ont peut-être de l'expérience que vous n'avez pas ou qu'il sont naturellement cool et simple...
  - On ne prend pas le temps suffisant
    - Souvent une problématique jamais rencontré ou un peu compliqué  ne se resoud lentement la première fois. Très régulièrement une pause ou même une nuit de sommeil peuvent être l'occasion d'un déclic.
    - Ne pas hésiter à prendre du temps même si on a l'impression d'être bloqué, ne pas hésiter à s'arreter puis à reprendre
  - On veut résoudre le probleme d'un seul coup alors que l'ordinateur fonctionne par étape
    - Donner l'exemple en montrant un tableau de deux éléments au tableaux
      - On demande au public de dire quel est l'élément le plus petit -> on trouve facilement
      - On demande comment l'ordinateur trouve l'élément le plus petit -> if (tab[0] < tab[1] ) { return tab[0]}
    - On demande ensuite la même chose pour un tableau à trois élément
      - Facile pour l'homme
      - Plus compliqué par la machine
  - Importance du brouillon, du papier
    - L'écran donne moins de potentiel pour la créativité ( on est limité au clavier)
    - Le papier permet de gribouiller, de dessiner des tableaux, des diagrames, du texte dans tous les sens...
    - D'ailleurs on va commencer par ça tous ensemble au tableau, laisser libre cours à son immagination sans se donner de limite
    - Ne pas hésiter à se forcer à réfléchir betement pour pouvoir transposer notre reflexion à l'ordinateur.
  - Importance du silence
    - On va essayer de passer deux fois 1h15 en silence sur le problème de l'algo de Tri, personne ne parle, pour ne pas déconcentrer les autres. Personne ne dit s'il a fini ou pas, on cache sa joie! Quand vous pensez avoir fini vous m'envoyez votre code pour que je le teste et le valide et vous donne un exercice suivant.



## Mercredi
### Algorithmique
- On s'arrete sur l'algo de tri jusqu'à ce que tout le monde ait le déclic
  - Voir plusieurs approches
    - Plusieurs témoignage de personne qui sont arrivées à résoudre le probleme
    - Explication par différent biais
    - Explications individuelles
    - Décomposition du probleme pour une approche progressive
- Pour ceux qui ont assimilés
  - Learning by teaching: transmettre sa compréhension à d'autres.
  - Approfondissement par d'autres exercices
    - (Liste d'exercices)[http://pise.info/algo/enonces5.htm]
    - Algorithme de recherche simple
    - Recherche Dichotomique


## Jeudi
-On continue sur la lancée, objectif tout le monde a le déclic de la gymnastique alogrithmique.

## Vendredi
### Algo en PHP, un cas concret issu du projet SPH
1. Soit le tableau suivant à insérer dans une page php:
``` javascript
$tabChantier = [
  [1999, 'Janvier' 'Chantier de monsieur dupont'],
  [1999, 'Mars', 'Réparation toiture'],
  [1999, 'Juillet', 'Entretien jardin'],
  [2000, 'Mars','Transport materiel'],
  [2000, 'Avril', 'Peinture']
];
```
2. Constituez le diagramme de classe UML
- Classe ChantierManager qui contiendra un tableau de chantier
- Classe Chantier qui contiendra les informations d'un chantier

3. Implementation des classes en PHP

4. Creez les instances de Chantier à partir du tableau

5. Faire une methode displayListeChantierHTML()
La méthode doit parcourir le tableau et faire en sorte de générer le Html suivant pour avoir des sections pour chaque année.

``` html
<h1>Listing des chantiers</h1>
<h2>Année 1999</h2>
<table>
  <tr><th>Mois</th><th>Nom Chantier</th></tr>
  <tr><td>Janvier</td><td>Chantier de monsieur dupont'</td></tr>
  <tr><td>Mars</td><td>Reparation toiture</td></tr>
  <tr><td>Juillet</td><td>Entretien jardin</td></tr>
</table>
<h2>Année 2000</h2>
<table>
  <tr><th>Mois</th><th>Nom Chantier</th></tr>
  <tr><td>Mars</td><td>Transport materiel</td></tr>
  <tr><td>Avril</td><td>Peinture</td></tr>
</table>
```




