# API
## Ajout de route
Pour ajouter une route à l'API, il suffit d'ajouter un ficher .ts dans le dossier route, nommé selon le verbe d'opération HTTP et situé dans la même structure que pour l'URL

P.ex: `/routes/foo/bar/get.ts`
ajoute une route `/foo/bar` sur laquelle on peut `[GET]`

Le fichier typescript doit exporter une fonction de type RouteHandler, qui est exporté par `/models/index.ts`

### Slug
Pour ajouter une route avec un slug (route dynamique), il suffit de créer un dossier nommé `slug` dans l'url.

## Configuration de l'api

### Fichier .env
1. Dans l'arborescence des fichiers allez sur `[2023-CCH-PO-Circuit-et-API/api]` et créez un fichier .env
2. Ajouter cette ligne au .env :
```
DATABASE_URL="postgresql://`nomUtilisateur`:`motDePasse`@`adresseIP`:`Port`/postgres?schema=cars"
```
### Commande pour configurer l'api
1. Ouvrez un terminal
2. Faites `npm install -g ts-node typescript`
3. Ensuite faites `cd api`
4. Faites `npm install dotenv` et `npm install @types/node --save-dev`¨
5. Faites `npx prisma generate`


## Tester le fonctionnement
Aller dans le dossier api dans le terminal puis lancer `npm run dev` et sélectionner le localhost pour accéder à l'api.

# Front
## Ajout de page
1. Créer un nouveau composant Vue dans le dossier `.\front\src\views\`
2. Dans le nouveau composant ajouter changer la balise ouvrante de script pour `<script lang="ts" setup>`. Changer aussi la balise de style pour `<style lang="scss" scoped>`.
3. Dans le router ajouter : ```
    {
      path: '/<lien choisi pour accèder à la page>',
      name: '<nom de la page>',
      component: '<Nom du composant>'
    }```

## Configuration fichier .env
1. Dans l'arborescence des fichiers allez sur `[2023-CCH-PO-Circuit-et-API/front]` et créez un fichier .env
2. Ajoutez ces lignes :
```
VITE_ROUTE_API=https://gp.divtec.ch/api/
VITE_URL_LIVE_YOUTUBE=https://www.youtube.com/watch?v=-AnV9s6B-Vo
VITE_DOMAIN_NAME=gp.divtec.ch
```


## Tester le fonctionnement
Aller dans le dossier front dans le terminal puis lancer `npm run dev` et sélectionner le localhost pour accéder au site.

# Websocket
## Ajout d'évènement
Pour émettre un évènement sur le websocket, il suffit, n'importe ou dans le code, d'utiliser la fonction `emitEvent()` dont la signature est `emitEvent: (io: EventBroadcaster, eventName: string, data: any) => Promise<void>`. Elle est trouvable dans `/clients/socketio.ts`, et permet d'émettre l'evenement eventName sur le broadcaster io, avec les données data.