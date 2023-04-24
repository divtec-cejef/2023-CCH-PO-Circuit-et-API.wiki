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
```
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
```
describe("Root", () => {
    it("should return 'It works'", (done) => {
        chai.request("localhost:3000").get("/")
            .then((res) => {
                expect(res).to.have.status(200);
                expect(res.text).to.equal("It works");
                done();
            })
    })
})
```

# Configuration de package.json
Pour pouvoir lancer les tests avec la commande `npm run test`, il faut ajouter la commande pour lancer les tests dans le fichier package.json.

```
"scripts": {
    "test": "npx mocha -r ts-node/register **/*.test.ts --exit",
}
```

# Intégration des tests en GitHub Action
