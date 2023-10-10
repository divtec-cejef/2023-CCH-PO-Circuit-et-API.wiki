## TypeScript
1. Création d'un dossier
1. Ouvrir un terminal dans le dossier
1. Executer `npm init -y` pour créer un nouveau projet Node
1. Executer `npm i --save typescript @types/node ts-node` pour y installer typescript
1. Executer `npx tsc --init` pour initialiser typescript sur le projet
1. Aller dans le fichier `package.json`
1. Dans `scripts`, ajouter `"dev": "npx nodemon ./index.ts",`

## Vue.JS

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
2. ```ts
    export default define Config ({
      // ...some configs 
      server: {
        port: 3000,
      },
    });
    ```
