## Pré-requis

* Docker Desktop installé.
* Compte Docker Hub créé.
* Visual Studio Code : facultatif, mais ce manuel assume son utilisation.

## Préparation du projet pour déploiement

* Dans un Terminal, depuis le répertoire dédié au projet, récupérer le code depuis son dépôt GitHub :
```
git clone https://github.com/vanoud/Trigger-project.git
```

* Lancer Docker Desktop.

* Depuis le Terminal, dans le répertoire du projet, le construire sous Docker :
```
docker build -t trigger-projet .
```

* Lancer le projet :
```
docker run -i -p 5000:5000 trigger-projet
```
* Ouvrir un navigateur internet et pointer sur [[http://127.0.0.1:5000/signup]] .
* Créer un compte.
* Puis créer une chatroom depuis la page [[http://localhost:5000/create-room]] en renseignant bien son Nom, utilisateurs et thème. Par exemple :
  * Nom : pour ou contre
  * Utilisateurs : vanoud, admin
  * Thème : politique