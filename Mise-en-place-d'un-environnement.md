# TypeScript
Lorsque nous programmons avec javascript, il devient vite flagrant que le manque de Types peut vite provoquer de petites erreurs qui pourraient facilement être évitées.

Il existe pour cela TypeScript, qui a pour simple fonctionnalité d'ajouter des types à javascript. Il est intéressant de noter que tout javascript valide est TypeScript valide, mais tout TypeScript valide n'est pas javascript valide.
De ce fait, il y a besoin de mettre en place un "transpilateur", qui aura pour effet de transformer notre TypeScript en javascript.

A côté de TypeScript, nous allons aussi utiliser nodemon, qui permet de surveiller les changements d'un fichier et de redémarrer l'intérpréteur à chaque changement. nodemon nous recommande aussi d'installer Node.TS, qui permer de lancer un fichier TypeScript sans s'occuper de la transpilation.

## Mise en place de typescript sur le système
_Cette étape n'a besoin d'être effectué qu'une seule fois par système_
1. Installer [Node.JS](https://nodejs.org/en)
1. Executer `npm i -g nodemon` pour installer l'outil d'écoute de changements

## Création d'un nouveau projet
1. Création d'un dossier
1. Ouvrir un terminal dans le dossier
1. Executer `npm init -y` pour créer un nouveau projet Node
1. Executer `npm i --save typescript @types/node ts-node` pour y installer typescript
1. Executer `npx tsc --init` pour initialiser typescript sur le projet

## Lancer un programme typescript
Executer `npx nodemon <nom du fichier>.ts`. Cette commande aura pour effet de lancer l'interpréteur Node.TS sur le projet, et le redémarrera à chaque changement du fichier.

Il est possible d'écrire `rs` dans la console pour forcer le redémarrage de Node.TS

### Configurer Nodemon
Il est possible de modifier le comportement de nodemon en utilisant les drapeaux (paramètres commençant par un ou deux tirets "-"). Cependant, la liste des drapeaux peux vite devenir très longue.

Pour remédier à cela, il est possible d'utiliser [un fichier de configuration](https://github.com/remy/nodemon#config-files) en utilisant la clé `"watch"` ou directement d'intégrer la configuration de nodemon au [fichier de configuration du projet (package.json)](https://github.com/remy/nodemon#packagejson)

### Inclure d'autres fichiers
Si plusieurs fichiers ont besoin d'être surveillés, il est possible d'utiliser le drapeau `--watch <répertoire>`. [Voir la documentation](https://github.com/remy/nodemon#monitoring-multiple-directories)

Il est possible d'inclure cette option dans la configuration.

### Inclure d'autres extensions
Par défaut, nodemon ne va surveiller que les fichiers ayant comme extension `.js`, `.mjs`, `.coffee`, `.litcoffee` et `.json` ainsi que l'extension du fichier fourni. Pour modifier ce comportement, il est possible d'utiliser le drapeau `-e <extension>`. [Voir la documentation](https://github.com/remy/nodemon#specifying-extension-watch-list)

Similairement à `--watch` il est possible de l'inclure dans la configuration.

## Configurer TypeScript sur WebStorm
_On peut intégrer TypeScript à WebStorm d'une manière très simple, afin de lancer le programme avec le bouton play._

Pour ce faire : 
1. Ouvrir le fichier **package.json** 
2. Dans l'élément "scripts", ajouter la clé "start". Y ajouter la ligne suivante : `npx nodemon <...>` 
3. Aller ensuite dans la configuration des scripts d’exécution de **WebStorm** en haut à droite de l'écran. 
4. Sur l'écran qui s'est ouvert, cliqué sur le ➕.
5. Sélectionnez **npm**, et dans le champs scripts spécifier `start`

# Vue.js

## Création d'un projet

1. Créer un nouveau projet.
2. Ouvrir un terminal dans celui-ci.
3. Exécuter : `npm init vue@latest`
4. Comme nom de projet, entrer simplement `.`. 
5. Faire ensuite les choix suivants : 
    * Add TypeScript : **Yes**
    * Add JSX Support : **No**
    * Add Vue Router for Single Page Application development : **Yes**
    * Add Pinia for state management : **No**
    * Add Vitest for Unit Testing : **No**
    * Add an End-to-End Testing Solution : **No**
    * Add ESLint for code quality : **Yes**
    * Add Prettier for code formatting : **No**
6. Lancer ensuite `cd <nomProjet>`
7. Lancer `npm install`
8. On peut ensuite lancer le projet avec `npm run -- --dev` 
 
## Configuration 
### Strict mode
1. Ouvrir le fichier **tsconfig.json**
2. Créer une nouvelle clé "scrit" dans "compilerOptions".
3. Lui affecter simplement la valeur `true`.

### Changement de port de Vite
1. Ouvrir le fichier **vite.config.ts**.
2.
 export default define Config ({
  // ...some configs 
server: {
    port: 3000,
  },
});

# Docker
## Mise en place
1. Installer Docker depuis le site officiel.

## Base de données
1. Ouvrir un terminal et entrer dans le dossier du docker-compose.yml
2. Lancer le la commande `docker compose up -d`
3. Pour gérer les crédentials de la base, créer un fichier créer un fichier nommé `.env` contenant `DB_PASSWORD=<MotDePasse>` _(sans les chevrons)_ Ce fichier est ignoré par git.

# Environnement de développement pour l'API 
1. Cloner le repo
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

# Environnement Jelastic
<img src="https://user-images.githubusercontent.com/94681693/235131007-d85998d0-4f06-42c5-9765-1ced2fd7413b.png"  width="400"></img>
## Postgres
1. Créer le nœud de base de donnée Postgres. Version : `PostgreSQL 15.2`
2. Au niveau des **paramètres** de l'**environnement**, sous **Points d'arrivée**, ajouter un point d'arrivée qui s'applique au nœud de Postgres

![image](https://user-images.githubusercontent.com/94681693/235132837-8e88f014-801e-4078-8427-0d78fc99b632.png)

le port de sortie ne peut pas être changer il est choisi automatiquement.

## API
1. Créer un nœud NodeJS en choisissant **NPM** comme manageur de packet.
2. Modifier la variables d'environnement `ROOT_DIR` par `/home/jelastic/ROOT/api`
3. Configurer le port de sortie (3000) de l'api en ajoutant la variable d'environnement `JELASTIC_EXPOSE` contenant `3000`
4. Configurer l'auto déploiement avec GitHub.

## Configurer un auto déploiement avec GitHub
1. Depuis une des session de terminal ssh qui se trouve dans l'environnement, générer un couple de clé publique/privée.
2. Ajouter la clé public sur le répertoire GitHub, dans **Settings**, **Deploy keys**, **Add deploy key**, coller la clé publique, mettre un titre et ajouter la clé.
3. Sur Jelastic, dans **Paramètres**, **Clés SSH**, **Clé privées**, **Ajouter une clé privée**, mettre un nom et coller la clé privé, ensuite enregistrer la clée
4. Dans le **Gestionnaire de déploiement**, **Ajouter un répertoire**, configurer le répertoire comme ci-dessous

![image](https://user-images.githubusercontent.com/94681693/235142662-b9f33efc-e6fd-4ca2-8d0a-edecaeb2c15e.png)

5. Au niveau du déploiement du noeud sur lequel on veut déployer le répertoire, cliquer sur **Déployer à partir de Git / SVN** et configurer le comme ci-dessous :

![image](https://user-images.githubusercontent.com/94681693/235143632-7573e84c-e858-4327-b420-9a856cacdeb4.png)


## Vue
1. Créer un nœud NodeJS en choisissant **NPM** comme manageur de packet
2. Modifier la variables d'environnement `ROOT_DIR` par `/home/jelastic/ROOT/front`
3. Configurer le port interne de docker (8080) de l'application Vue en ajoutant au contenue de la variable d'environnement `DOCKER_EXPOSED_PORT` `8080` après une virugle
4. Configurer l'auto déploiement avec GitHub. Comme dans l'exemple du dessus

## SSL
Il faut activer le SSL

## NGINX
1. Ajouter un noeud NGINX
2. Dans le dossier `/etc/nginx/conf.d` créer un fichier `my.conf`
3. Ajouter le code suivant pour configurer les accès http
```nginx
http {
 server {
    listen 80;
    location / {
  		proxy_pass http://10.100.15.243:8080;
    }
  
  	location /api {
  		rewrite /api/(.*) /$1  break;
  		proxy_pass http://10.100.5.29:3000;
  	}
 }
}
```
4. Dans le fichier `/etc/nginx/nginx.conf` commenter la ligne `include /etc/nginx/nginx-jelastic.conf;` et ajouter la ligne `/etc/nginx/nginx.conf`

