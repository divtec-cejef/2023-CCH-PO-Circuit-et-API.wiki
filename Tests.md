# Installation des librairies pour les tests
Afin de pouvoir faire des tests sur nos endpoints, il est nécessaire d'installer les deux librairies suivantes :
1. Mocha
> * `npm i mocha`
> * `npm i @types/mocha`

2. Chai
> * `npm i chai`
> * `npm i chai-http`
> * `npm i @types/chai-http`

# Configuration de package.json
Pour pouvoir lancer les tests avec la commande `npm run test`, il faut ajouter la commande pour lancer les tests dans le fichier package.json.

```
"scripts": {
    "test": "npx mocha -r ts-node/register **/*.test.ts --exit",
}
```

# Intégration des tests en GitHub Action
