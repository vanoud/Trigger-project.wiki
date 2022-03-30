Cette méthode fonctionne sur Linux ou sur une machine Windows.

## Pré-requis
* git
* Python >=3.9
* Python Virtualenv

## Installation

* Cloner le dépôt :
```
git clone https://github.com/vanoud/Trigger.git
```

* Depuis le répertoire du projet, créer un environnement virtuel :
```
py -3 -m venv venv
```

* Activer l'environnement virtuel nouvellement créé :
```
venv\Scripts\activate
```

* Installer Flask et autres dépendances :
```
pip install -r requirements.txt
```

## Pour lancer le projet

* Se placer dans le répertoire du projet

* Activer l'environnement virtuel nouvellement créé :
```
venv\Scripts\activate
```

* Lancer flask :
```
flask run
```

* Depuis un navigateur, se connecter à [http://127.0.0.1:5000/](http://127.0.0.1:5000/)