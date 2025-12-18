# Statistique
## Mettre à jour les statistiques
1) Dans WebStorm, aller dans `File` -> `New` -> `Project from Version Control`
2) Coller l'url de ce dépot github et selectionner `Clone`
3) Créez une nouvelle branche et nommez la `statistique-année` (année: c'est l'année actuelle des portes ouvertes)
4) Ouvrez le terminal de WebStorm (`alt + f12` ou `alt + fn + f12`)  
5) Vérifiez que vous êtes bien à la racine du projet (`PS C:\cheminDuProjet\2023-CCH-PO-Circuit-et-API>`)
6) Lancez `npm install pg`
7) Puis `node run-sql.js` et spécifiez l'année (suivez les instructions se trouvant sur le terminal)
8) Pour valider la mise à jour des statistiques, allez dans le dossier [`/resultats-statistique`], et vérifiez si vous trouvez un fichier se nommant [`resultatStat_année1-année2.json`]
9) Ensuite, sur le projet webStorm, allez dans [`/front/src/views/StatistiqueView.vue`]
10) vous trouverez ceci : 
```
import stat2024A2025 from '../../../resultats-statistique/resultatStat_2024-2025.json';
import stat2025A2026 from '../../../resultats-statistique/resultatStat_2025-2026.json';

const statistiquesParAnnee = {
  '2024-2025': stat2024A2025,
  '2025-2026': stat2025A2026
};
```
11) Admettons par exemple, que vous voulez ajouter l'année 2026-2027. Ajoutez ces lignes dans le code ci-dessus : 
```
import stat2026A2027 from '../../../resultats-statistique/resultatStat_2026-2027.json'; // ajoutez ceci

const statistiquesParAnnee = {
  '2024-2025': stat2024A2025,
  '2025-2026': stat2025A2026,
  '2026-2027': stat2026A2027, // ajoutez ceci
};
```
## Mettre en production
1) Faites une pull request de la branche `statistique-année` à `main` et validez-la
2) Demandez les accès pour Jelastic Cloud (se trouve dans Infomaniak, dans la section cloud computing) à un professeur (par exemple : Normand Paratte)
3) Une fois cela fait, connectez-vous à Jelastic avec ces accès
4) Puis, allez dans [`Voitures PO 2023 - 2025`], puis [`Vue`], puis [`Déploiements`] et enfin [`ROOT`]. 
5) En survolant le `ROOT`, vous verrez une flèche verte qui pointe vers le bas, cliquez dessus pour mettre vos modifications en production (cela peut prendre un certain temps

Maintenant, vous pouvez consulter les statistiques sur [`https://gp.divtec.ch/admin/statistique`](https://gp.divtec.ch/admin/statistique)

