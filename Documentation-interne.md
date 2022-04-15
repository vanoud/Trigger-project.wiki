# Utilisation de Git

## Organisation de base

Le projet utilise [Git-flow](http://danielkummer.github.io/git-flow-cheatsheet/).

La branche de production est nommée "main" (et non "master"). Son contenu est pleinement fonctionnel.

La branche de développement est nommée "dev (et non "develop"). Son contenu peut ne pas être opérationnel.

Les fonctionnalités sont développées sur des branches à part - basées sur dev - et qui sont supprimées une fois la fonctionnalité finalisée.

## Initialiser le dépôt sur sa machine

Cette procédure est à réaliser lors de l'installation/réinstallation du dépôt sur sa machine. Elle n'est pas à effectuer à chaque utilisation du dépôt.

Le membre de l'équipe doit effectuer les actions suivantes : 

* Sur sa machine locale, se placer dans un répertoire pouvant accueillir le répertoire du projet.
* Cloner le projet avec la commande :
```
git clone
```
* Se rendre dans le répertoire téléchargé : 
```
cd .\Trigger-project\
```
* Se placer sur la branche dev
```
git checkout dev
```
* Initialiser git-flow sur sa machine : 
```
git flow init
```
* Répondre de la façon suivante aux questions posées : 
  * "Branch name for production releases:" main
  * "Branch name for "next release" development:" dev
  * Le reste doit être laissé par défaut (appuyer 5 fois sur la touche "Entrée")

## Travailler sur une fonctionnalité

* S'assurer d'être sur la branche dev et que celle-ci est à jour en local : 
```
git checkout dev
git pull
```
* Créer une branche pour la nouvelle fonctionnalité : 
```
git flow feature start <nom_de_la_fonctionnalite>
```
* Faire son premier commit sur cette nouvelle branche :
```
git commit -m "<nom_de_la_fonctionnalite> init"
```
* Le premier push est un peu particulier, vu que l'on créé la branche sur le dépôt distant :
```
git push --set-upstream origin feature/<nom_de_la_fonctionnalite>
```
* Travailler ensuite comme d'habitude. Commits et Pushes fonctionnent de manière standard.

## Supprimer une branche créée pour une fonctionnalité

* Quand le développement de la fonctionnalité est terminé, qu'elle est prête à être poussée dans dev et que la branche spécialement créée pour la fonctionnalité peut être fermée : 
```
git flow feature finish <nom_de_la_fonctionnalite>
```
* Et pousser ces changements sur le dépôt distant : 
```
git push
```

## Rebase ou merge ?
REBASE !