## Objectifs
- Présentation d'une réalisation professionelle
- Initiation à la POO et UML
- Approfondissement outils et methodes GIT


***
## Lundi
- Projets pédagogiques

## Mardi
- Finalisation des projets pédagogiques

## Mercredi
- Présentation des projets pédagogiques
- POO
  - variables et constantes de classes
    - const VOLUME_RESERVOIR = 60;
    - public static nbVoiture = 0;

## Jeudi

### 1) GIT, Supprimer les derniers commits
- Cas d'utilisation: Vous vous appercevez que un ou plusieurs des derniers commit sont à supprimer, vous désirez donc revenir en arrière. Faites un git log pour savoir jusqu'à quel commit vous voulez revenir, copiez le commit sur lequel vous voulez revenir. Puis lancer la commande suivante "git reset --hard <numéro de commit>". Attention cela à supprimé les commits en local, à cette étape vous pouvez toujours les récupérer grace au dépot distant ( git pull). Si vous voulez valider cette suppression il va valloir pousser votre branche de manière forcée ( car le dépot distant est en avance sur vous ), voici la commande "git push origin master --force" ( Attention maintenant les commit sont vraiment supprimés à la fois en local et sur le repo)
- Commandes utilisées:
  - git log
  - git reset --hard <numéro de commit>
  - git push origin master --force

### 2) GIT, Le remisage
- [Le remisage](https://git-scm.com/book/fr/v1/Utilitaires-Git-Le-remisage)
- Cas d'utilisation: Vous êtes entrain de travailler sur votre branche et quelqu'un vous demande de réaliser un fix rapidement sur master. Vous n'êtes pas en état de commiter votre travail sur votre branche actuelle du coup vous allez mettre de coté temporairement ce travail ( git stash ), passser sur master pour faire le fix rapidement le commiter et le pusher, puis vous revenez sur votre branche et vous récupérer votre travail avec "git stash pop"
- Commandes utilisées:
  - git stash
  - git stash pop
- Réalisation par binome d'un scénario pour expliquer à un public et en live programming, l'utilité et le fonctionnement du remisage.
- Présentation en live programming d'un ou deux scénarios



### 3) POO, Initiation Heritage et diagramme de classe UML
- [Graphikart](https://www.grafikart.fr/formations/programmation-objet-php)
- Ecoute ensemble de plusieurs chapitres suivi de commentaires et cas pratiques.
- Présentation de l'Heritage avec une approche UML
  - Définition de UML: [Unified Modeling Language]("https://fr.wikipedia.org/wiki/UML_(informatique)")
  - Présentation de la modélisation d'une classe
    - Zone1: Titre de la classe
    - Zone2: Propriétés avec visiblité ( +, #, -) et types
    - Zone3: Methodes avec visibilité (+, #, )
  - Modélisation effectives au tableau de deux classes: Velo et Voiture mise cote à cote ( prévoir espace pour la classe mère dans un second temps). Demander aux élèves d'ajouter quelques caractéristiques ( propriétés) et comportements ( methodes ) associés.
  - Demander aux apprenants ce qu'ils peuvent observer:
    - Similarité de certains attributs, methodes
    - Ce sont tous les deux des véhicules
  - Introduire à l'héritage qui va permettre de factoriser les éléments communs
  - Montrer comment implémenter le Diagramme de classe en php
    - Un fichier par classe
    - Faire des require_once pour ne pas inclure les fichiers en double
    - Introduction au mot clef PHP extends pour mettre en place le mécanisme d'heritage
    - Demander aux apprenants de réaliser l'implémentation du modèle et de le tester

## Vendredi
- Matin: POO, Particularités de l'héritage
  - Redéfinition du constructeur dans la classe fille
  - Redéfinition de méthode ( exemple avertisseur ) en live programming
  - Notion de méthode abstraite
- Déjeuner avec la team Carcassonne et Jean-François Kappes
- Après-midi: POO, Actions pédagogiques menées par Jordan l'après midi

