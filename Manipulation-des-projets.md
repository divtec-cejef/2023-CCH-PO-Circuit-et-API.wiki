# API
## Ajout de route
Pour ajouter une route à l'API, il suffit d'ajouter un ficher .ts dans le dossier route, nommé selon le verbe d'opération HTTP et situé dans la même structure que pour l'URL

P.ex: `/routes/foo/bar/get.ts`
ajoute une route `/foo/bar` sur laquelle on peut `[GET]`

Le fichier typescript doit exporter une fonction de type RouteHandler, qui est exporté par `/models/index.ts`

### Slug
Pour ajouter une route avec un slug (route dynamique), il suffit de créer un dossier nommé `slug` dans l'url.

# Front
## Ajout de page
# Websocket
## Ajout d'évènement