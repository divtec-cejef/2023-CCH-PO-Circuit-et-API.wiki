# **⚠️⚠️ Les tests ont été désactivé pour faciliter la mise en production ⚠️⚠️**


# Installation des librairies pour les tests
Afin de pouvoir faire des tests sur nos endpoints, il est nécessaire d'installer les deux librairies suivantes :
1. Mocha
> * `npm i mocha`
> * `npm i @types/mocha`

2. Chai
> * `npm i chai`
> * `npm i chai-http`
> * `npm i @types/chai-http`

# Écriture des tests
Les tests sont écrits dans un fichier nommé `api.test.ts` qui se trouve dans un dossier nommé `test` à la racine de l'API. 
En-tête du fichier de tests :
```ts
process.env.NODE_ENV = "test";
import "../index";
import * as models from "../models";

//Require the dev-dependencies
import chai from 'chai';
import chaiHttp from "chai-http";
import "mocha";
const should = chai.should();

chai.use(chaiHttp);

const expect = chai.expect;
```
Exemple de test pour l'API :
```ts
describe("Root", () => {
    it("should return 'It works'", async () => {
        const res = await chai.request("localhost:3000").get("/")
        expect(res).to.have.status(200);
        expect(res.text).to.equal("It works");
    })
})
```

# Configuration de package.json
Pour pouvoir lancer les tests avec la commande `npm run test`, il faut ajouter la commande pour lancer les tests dans le fichier package.json.

```package.json
"scripts": {
    "test": "npx mocha -r ts-node/register **/*.test.ts --exit",
}
```

# Intégration des tests en GitHub Action
Pour pouvoir lancer les tests automatiquement, il faut utiliser les GitHub Action.

Pour ce faire, il faut créer un fichier `tests.yml` dans `.github/workflows`. Ce fichier est la déclaration de notre action

On veut que nos tests se lancent à la création d'une pull request. Pour ce faire, le fichier doit au minimum contenir ceci:
```test.yml
on: 
  pull_request:
    branches:
    - main
```

Le reste du fichier est propre à chaque projet, et le fichier d'action de ce dépôt est disponible [ici](https://github.com/divtec-cejef/2023-CCH-PO-Circuit-et-API/blob/main/.github/workflows/tests.yml)