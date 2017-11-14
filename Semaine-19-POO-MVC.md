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
  - Attention aux objets contenus dans Personne qui seront passés par défaut par reference. Si le traitement voulu est de copier ces propriétés par valeur il faudra le préciser dans la méthode magique __clone().





## Mercredi


## Jeudi


## Vendredi



