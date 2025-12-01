# API
## Ajout de route
Pour ajouter une route à l'API, il suffit d'ajouter un ficher .ts dans le dossier route, nommé selon le verbe d'opération HTTP et situé dans la même structure que pour l'URL

P.ex: `/routes/foo/bar/get.ts`
ajoute une route `/foo/bar` sur laquelle on peut `[GET]`

Le fichier typescript doit exporter une fonction de type RouteHandler, qui est exporté par `/models/index.ts`

### Slug
Pour ajouter une route avec un slug (route dynamique), il suffit de créer un dossier nommé `slug` dans l'url.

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

## Tester le fonctionnement
Aller dans le dossier front dans le terminal puis lancer `npm run dev` et sélectionner le localhost pour accéder au site.

# Websocket
## Ajout d'évènement
Pour émettre un évènement sur le websocket, il suffit, n'importe ou dans le code, d'utiliser la fonction `emitEvent()` dont la signature est `emitEvent: (io: EventBroadcaster, eventName: string, data: any) => Promise<void>`. Elle est trouvable dans `/clients/socketio.ts`, et permet d'émettre l'evenement eventName sur le broadcaster io, avec les données data.