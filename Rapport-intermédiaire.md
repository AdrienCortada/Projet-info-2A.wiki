## Intro + Cas utilisation

Globalement TB niveau redaction et CU, sur la granularité je ne sais plus ce que je vous ai dit sur le détail définir/supprimer, vous auriez pu élaguer mais ça ne vous pénalise pas ici, par contre changez pour le rapport final.

## Organisation

TB

## Outils

TB et bonne idée

## Classes

Vous auriez pu utiliser une liste de type plutot que liste[int].

Je ne comprends pas la fonction add_type dans type, elle ajoute a un "dictionnaire" de type qui n'est pas un attribut de type.

Y a t il un dictionnaire dans chaque sous objet? Le rajouter.

Fonctionnellement : J'imagine que c'est une sorte de constructeur pour le IMPORT_JSON

Sinon OK.


La gestion de l'ordre d'alimentation du dictionnaire sera du coup lié a la gestion de cas d'erreurs spécifiques.

## Activité

OK

## Package

La fleche est dans le mauvais sens entre DAO et service, c'est Service qui utilise DAO pour appeler les methode de save

Classe est censé uniquement servir et ne pas importer de classes autres. C'est le package service qui fait le job.

Sinon la logique de couche est bonne.


## BDD

TB
