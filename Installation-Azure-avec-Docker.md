# Déploiement sur Azure avec Docker

## Pré-requis

* Docker Desktop installé.
* Compte Docker Hub créé.
* Compte Azure avec droits de création de Groupe de Ressources.
* Visual Studio Code : facultatif, mais ce manuel assume son utilisation.

## Préparation du projet pour déploiement

* Dans un Terminal, depuis le répertoire dédié au projet, récupérer le code depuis son dépôt GitHub :
```
git clone https://github.com/vanoud/Trigger-project.git
```

* Editer le fichier Trigger-project/templates/view-room.html :
  * Commenter la ligne 98 :
  ```
    //const socket = io.connect("127.0.0.1:5000");
  ```
  * Décommenter la ligne 99 et remplacer "trigger22" par le nom de votre choix. "triggeraz" est ici utilisé pour l'exemple :
  ```
    const socket = io.connect("http://triggeraz.azurewebsites.net");
  ```

* Lancer Docker Desktop.

* Depuis le Terminal, dans le répertoire du projet, le construire sous Docker :
```
docker build -t trigger-projet .
```

* Depuis le Terminal, dans répertoire du projet, se connecter à Docker avec un compte Docker Hub :
```
docker login
```

* Entrer le mot de passe du compte Docker Hub sur demande.

* Dans un navigateur internet :
  * Naviguer vers [[https://hub.docker.com/]].
  * Se connecter avec le même compte Docker Hub.
  * Créer un dépôt Docker Hub (bouton "Create Repository") :
    * Il est ici nommé "trigger-projet" pour l'exemple.
	* Il est préférable qu'il soit privé.

* Depuis le Terminal, dans le répertoire du projet :
  * Tagger le projet dans son état actuel :
  ```
  docker tag trigger-projet [docker_username]/trigger-projet:V1.0
  ```
  * Pousser le conteneur taggé sur Docker Hub :
  ```
  docker push [docker_username]/trigger-projet:V1.0
  ```

## Déployer sur Azure

* Depuis un navigateur internet :
  * Se rendre sur [[https://portal.azure.com/]].
  * Se connecter au compte Azure.
  * Se rendre dans la catégorie "Conteneurs" ([[https://portal.azure.com/#allservices/category/Containers]]).
  * Créer un "Registre de Conteneurs" (pour pousser le conteneur Docker dedans) :
    * Choisir le bon abonnement pour le projet.
    * Créer un groupe de ressource pour le projet (ici "triggeraz").
    * Donner un nom au registre (ici "triggeraz").
	* Choisir l'emplacement, SKU... de votre choix.
	* Il ne devrait pas y avoir d'autre configuration à modifier.
	* Créer la ressource.
  * Accéder au registre créé sur le site web et prendre en note le serveur de connexion (ici "triggeraz.azurecr.io").
  * Dans ce registre toujours, se rendre dans "Clés d'accès" (sous "Paramètres").
  * Activer l'"Utilisateur administrateur".
  * Noter l'identifiant et le mot de passe générés automatiquement.

* De retour dans le Terminal, au niveau du répertoire du projet :
  * Se connecter à Azure :
  ```
  az login
  ```
  * Se connecter au Registre de Conteneurs fraîchement créé :
  ``` 
  az acr login --name triggeraz
  ```
  * Connecter Docker au registre de conteneurs :
  ```
  docker login triggeraz.azurecr.io
  ```
  * Rentrer comme identifiant et mot de passe ceux de l'"Utilisateur administrateur" tout juste créé.
  * Tagger le projet sur Docker (pas besoin de préciser la version, Docker le fait automatiquement) :
  ```
  docker tag trigger-projet triggeraz.azurecr.io/trigger-projet
  ```
  * Pousser le conteneur Docker sur Azure :
  ```
  docker push triggeraz.azurecr.io/trigger-projet
  ```

* Depuis l'interface web d'Azure :
  * Se rendre dans [[https://portal.azure.com/#allservices/category/Web]].
  * Créer un nouveau "Service Applicatif Web" :
    * Onglet "Bases" :
	  * Groupe de ressource : triggeraz
	  * Nom : triggeraz
	  * Publier : Conteneur Docker
	  * Système d'exploitation : Linux
	  * Région : au choix
    * Onglet "Docker"
	  * Option : Conteneur unique
	  * Source d'image : Registre de Conteneurs Azure
	  * Registre : triggeraz
	  * Image : trigger-projet
	  * Balise : latest
	  * Pas de commande de démarrage.
    * Vérifier + créer

* Récupérer le lien sur la page du service. Ici, il s'agit de [[https://triggeraz.azurewebsites.net/]].

* Le provisionnement du service va prendre quelques minutes (< 10 min).

* A ce stade, il est possible de tester le projet :
  * Ouvrir un navigateur internet et se rendre sur [[https://triggeraz.azurewebsites.net/signup]].
  * Créer un compte.
  * Si le compte a bien été créé, l'utilisateur est redirigé sur la page de connexion : [[https://triggeraz.azurewebsites.net/login]].
  * S'identifier avec le compte créé.
  * L'utilisateur est redirigé vers la page d'accueil listant les débats publiques et nouvelles du service.
  * Créer un nouveau salon depuis la page [[https://triggeraz.azurewebsites.net/create-room]] en renseignant bien son Nom, utilisateurs et thème. Par exemple :
    * Channel : pour ou contre
    * Membres : gerard, admin
    * Sujets : politique
  * L'utilisateur est redirigé vers l'interface de débat.
  * Si il est possible de saisir un message et de le voir s'afficher dans l'espace de débat, tout est opérationnel.

Le projet est désormais utilisable sous Azure.
