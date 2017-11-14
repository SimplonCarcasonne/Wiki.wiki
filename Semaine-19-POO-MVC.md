## Objectifs
- Vue d'ensemble de la POO en PHP
- Introduction à l'organisation du code en MVC: Modèle Vue Controleur

***

## Lundi
### Un systeme de gestion de compte bancaire
1. Modéliser le system avec les classes suivantes:
- CompteManager
  - Proprietés: comptes, lastNumCompte
  - Methodes:
    - ouvrirCompte(Client cli, Conseiller com, depassementAutorise, depotInitial) :Vérifie que la personne n'a pas déja ouvert un compte si non ouvre le compte et l'ajoute à la liste des comptes.
    - cloturerCompte(Compte cpt) : Vérifie que le compte est à zero.
- Compte
  - Proprietés: numéro, solde, opérations, client, conseiller, depassementAutorise
  - Methodes:
    - credit(montant) : création  opération de crédit et modification du solde.
    - debit(montant): création opération de débit si le montant ne dépasse pas la réserve autorisé, modification du solde si besoin est.
    - bloquer: permet de bloquer toute opération
- Operation
  - Propriétés: montant, sens(débit ou crédit), commentaire
- Personne
  - Proprietés: id, nom, prenom
- Client
  - herite de Personne
  - Proprieté: conseiller qui a créé le client
- Conseiller
  - herite de Personne
  - Proprieté: nbClient : nombre de client suivis
2. Implémenter le system en PHP
  - Un fichier par classe
  - Utilisation du require_once pour l'inclusion des fichiers ou si non d'un autoloader.
  - Tester au fur et à mesure



## Mardi
### I. Affectation par valeur et par reference
1. Variables simples ( string, int... ) => Passage par valeur
``` php
$str1 = "Pierre";
$str2 = $str1;
$str2 = "Jean";

echo $str1; //Affiche Pierre
echo $str2; //Affiche Jean
```
- Conclusion: $str2 et $str1 sont bien deux variables distinctes.
- Pour forcer un passage par reference: $str2 = &$str1

2. Tableaux => Passage par valeur
``` php
$tab1 = [1,2,3];
$tab2 = $tab1;
$tab2[0] = 8;

echo $tab1; //Affiche [1,2,3]
echo $tab2; //Affiche [8,2,3]
```
- Conclusion $tab1 et $tab2 sont bien deux variables distinctes.
- Pour forcer un passage par reference: $tab2 = &$tab1

3. Objets => Passage par reference
``` php
$pers1 = new Personne("Pierre");
$pers2 = $pers1;
$pers2->setPrenom("Jean");

echo $pers1->getPrenom(); //Affiche Jean
echo $pers2->getPrenom(); //Affiche Jean
```
- Conclusion $pers1 et $pers2 font référence au même objet. On dit que $pers2 est un alias de $pers1.
- Pour forcer la création d'un nouvel objet:
  - $pers2 = clone $pers1
  - Attention aux objets contenus dans Personne qui seront passé par défaut par reference. Si le traitement voulu est de copier ces propriétés par valeur il faudra le préciser dans la méthode magique __clone().

### II. Exercice: Gérer le passage par valeur en cascade d'un objet.
1. Soit les classes suivantes:
``` php
class ApparenceVoiture
{
  private $couleur = "blanc";
  private $isVitreTeintes = false;
}

class ManuelEntretien
{
  private $nbKmVidange = 15000;
  private $nbKmDistribution = 100000;
  private $nbYearGazAirConditionne = 5;
}

class Voiture
{
  private $marque;
  private $serie;
  private $puissance;
  private $year;

  private $manuelEntretien;
  private $apparence;
}
```
2. Pour chaque classe définissez les accesseurs ( getters et setters) et un constructeur

3. Utilisez les classes
- Instanciez un ManuelEntretien et une ApparenceVoiture
- Instanciez une Voiture en passant en passant les parametres nécéssaires.

4. Creez d'autres voiture par clonage pour ne pas répeter l'initialisation de tous les parametres:
- Vous devez créer d'autres instances de Voiture qui soient des copies de l'instance précédente, la seule chose qui changera est la couleur. Voici comment pourrait se faire cette tache, testez:
``` php
$voiture1 = new Voiture("BMW", "Serie 3", 200, 2017);

$voiture2 = clone $voiture1;
$voiture2->getApparence()->setCouleur("Bleu");

$voiture3 = clone $voiture1;
$voiture3->getApparence()->setCouleur("Verte");

$voiture4 = clone $voiture1;
$voiture4->getApparence()->setCouleur("Rouge");

//On met les voitures dans un tableau
$tabVoiture = [$voiture1, $voiture2, $voiture3, $voiture4];

//On affiche toutes les couleurs de chaque voiture:
foreach($tabVoiture as $key => $voiture) {
  echo "Couleur voiture ".$key.": ".$voiture->getApparence()->getCouleur();
}
```

5. Testez votre code pour voir si la prise en compte de la modification des couleurs s'est bien passée. Si non essayez de comprendre pourquoi...



## Mercredi


## Jeudi


## Vendredi



