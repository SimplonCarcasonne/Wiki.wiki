## Objectifs
- Présentation d'une réalisation professionelle
- Initiation à la POO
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



### 3) POO, Initiation
- [Graphikart](https://www.grafikart.fr/formations/programmation-objet-php)
- Ecoute ensemble de plusieurs chapitres suivi de commentaires et cas pratiques.

## Vendredi
- POO
- Déjeuner avec la team Carcassonen et Jean-François Kappes

