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
1. Variables simples ( string, int... )
``` php
$str1 = "Pierre";
$str2 = $str1;

```
2. Tableaux
``` php
```
3. Objets
``` php
```



## Mercredi


## Jeudi


## Vendredi



