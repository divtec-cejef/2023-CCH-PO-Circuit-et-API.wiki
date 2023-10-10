# TypeScript
## Mise en place de typescript sur le système
_Cette étape n'a besoin d'être effectué qu'une seule fois par système_
1. Installer [Node.JS](https://nodejs.org/en)
1. Executer `npm i -g nodemon` pour installer l'outil d'écoute de changements


## Configurer TypeScript sur WebStorm
_On peut intégrer TypeScript à WebStorm d'une manière très simple, afin de lancer le programme avec le bouton play._

Pour ce faire : 
1. Aller dans la configuration des scripts d’exécution de **WebStorm** en haut à droite de l'écran. 
1. Sur l'écran qui s'est ouvert, cliqué sur le ➕.
1. Sélectionnez **npm**, et dans le champs scripts spécifier `dev`

# Vue.JS
_On peut configurer **Webstorm** pour que fin de lancer le serveur de développement avec le bouton play._

Pour ce faire : 
1. Aller dans la configuration des scripts d’exécution de **WebStorm** en haut à droite de l'écran. 
1. Sur l'écran qui s'est ouvert, cliqué sur le ➕.
1. Sélectionnez **npm**, et dans le champs **scripts** spécifier `dev -- --host`

# Docker
## Mise en place
1. Installer Docker depuis le site officiel.

## Base de données
1. Ouvrir un terminal et entrer dans le dossier du docker-compose.yml
2. Lancer le la commande `docker compose up -d`
3. Pour gérer les crédentials de la base, créer un fichier créer un fichier nommé `.env` contenant `DB_PASSWORD=<MotDePasse>` _(sans les chevrons)_ Ce fichier est ignoré par git.

# Environnement de développement pour l'API
2. Ajouter un fichier .env dans le dossier api contenant `DATABASE_URL="postgresql://<user>:<password>@<serveur>:<port>/<db>?schema=<schema>"`
3. Si le développement se passe avec docker, ajouter un `.env` dans docker contenant :
   * `DB_PASSWORD=<db password>`
   * `API_PORT=<port de l'api>`
3. Puis exécuter `docker compose up -d` dans le dossier docker
4. Le container d'api va télécharger tous les modules, ainsi que tirer la base de données. Il va redémarrer a chaque changement des fichiers du projet.
5. Il faut faire attention à ne pas mettre les fichiers et dossiers suivants sur le serveur:
   * .idea/
   * .git/
   * .DS_Store/
   * node_modules/
   * .env