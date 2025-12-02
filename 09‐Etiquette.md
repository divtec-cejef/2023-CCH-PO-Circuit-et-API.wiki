# Créer de nouvelle étiquette et mettre à jour la base de données
**⚠️ Les statistiques doivent déjà avoir été mise à jour avant de faire les étapes suivantes**

## Trouver les informations
**⚠️ Les actions suivantes doivent être fait sur google spreedsheet en non sur excel qui est moins personnalisable**

Pour récupérer les informations des nouvelles étiquettes et pour remplir la base de donnée avec de nouveau utilisateur il faut aller sur la google spreedsheet d’exemple (le lien n'est pas dans le github car il y a des mots de passe dessus).

Une fois dessus il faut aller sur la feuille `création-NEW-données`.

## Mettre à jour les mots de passe
Il faut ensuite remplir le premier champ password avec cette formule `=ALEA.ENTRE.BORNES(1000;9999)` puis étendre la case sur toute la colonne (C'est normal si le hash ne marche plus).

Une fois que toute la colonne des passwords est randomisé sélectionner la colonne en entier est copier là puis faite `ctrl `+ `maj` + `V` pour ne coller que les données. Si tout à bien fonctionner les cases password ne devrait plus contenir de formule, les mot de passe devrait avoir changé et le hash devrait fonctionner (si ce n'est pas le cas mettez à jour la feuille, si ce n'est toujours pas bon, refaite les étapes précédentes).

## Créer la nouvelle feuille de donnée
Quand toute les données sont prêtes faire `ctrl` + `A` sur l'une des cases du tableau afin de le sélectionner en entier et copier là. Créer alors une nouvelle feuille et appeler là : `PO-année`. Dans cette nouvelle feuille faite `ctrl` + `maj` + `V` pour ne coller que les données.

Si tout à correctement fonctionner vous avez donc une nouvelle feuille avec un tableau avec uniquement des données et aucune formule.

## Préparer les étiquettes
Pour préparer les étiquettes il faut dupliquer la feuille récemment créer et ne garder que les colonnes `lien`, `query_id` et `password`. Une fois qu'il ne reste que ces trois colonnes dans le document, quel sont dans l'ordre donnée auparavant et que le tableau se trouve tout en haut de la feuille cliquer sur `Fichier` puis `Télécharger` et enfin `Valeurs séparé par des virgules (.csv)` pour obtenir le fichier pour créer les étiquettes.

## Mettre les données dans la base de données
### Récupérer les données
Copiez toute les données de la colonne `SQL Script` présente sur la feuille `PO-année` dans un fichier texte présent seul dans un dossier. Puis renommez ce fichier `input.sql`.
Ajouter dans le même dossier un fichier python avec ce code : 
```
import re

# Lire le fichier SQL original
with open("input.sql", "r") as f:
    content = f.read()

# Remplacer les double "" par "
content = content.replace('""', '"')

# Supprimer les guillemets autour des I majuscule
content = re.sub(r'"([I])', r'\1', content)

content = re.sub(r'"\s*\n\s*(INSERT INTO)', r'\1', content)

# Sauvegarder le résultat
with open("output.sql", "w") as f:
    f.write(content)

print("Fichier corrigé généré : output.sql")
 ```
Lancer ce script python devrait généré, dans le même dossier, un fichier `output.sql`.
Vous pouvez ensuite ouvrir le fichier `output.sql` et contrôler qu'il contienne des requêtes sql utilisable (pas de guillemet au début et à la fin).

### Sauvegarder la bd 
Une fois que les requêtes pour ajouter les nouvelles voitures sont prêtes, il faut **CREER UNE SAUVEGARDE DE LA BD** pour éviter de supprimer malencontreusement des données. 

Pour ce faire il faut : 
1. aller sur la base de donné via webstorm ou datagrip
2. faire un click droit sur le schéma `cars`
3. sélectionner `Import/Export` puis `export with 'pg_dump'`
4. dans path to executable si vous avez installer PostgreSQL avec l'installateur officiel le fichier à sélectionner devrait se trouver ici : `C:\Program Files\PostgreSQL\<version>\bin\pg_dump.exe`
5. dans `statements` sélectionner `insert` puis cliquer sur `run`
6. aller ensuite contrôler que le fichier `pg_dump.sql` contiennent de quoi recréer des tables et les données (surtout les sections et les activitys)

### Supprimer les ancienne données
**Une fois que la sauvegarde (`pg_dump.sql`) a été effectuée et contrôler**
1. sélectionner les tables : `car`, `car_token`, `realise` et `token`.
2. faite un clic droit puis SQL Scripts et enfin Truncate...

Si il y a une erreur sélectionner cascade

Si tout a correctement fonctionné le table `activity` et `section` devrait avoir des données et les autres tables devrait être vide

Si vous avez également supprimé les données des tables `activity` et `section` alors aller les récupérés dans le fichier `pg_dump.sql`

### Ajouter les nouvelles données
Une fois que les tables `car`, `car_token`, `realise` et `token` ont été vidée :
1) faite clic droit sur le schéma `cars` de la base de données puis `new` et enfin `Query Console`
2) dans la Query Console copier tout le contenu du fichier `output.sql` créer précédemment grâce au script python
3) exécuter le code de toute la Query Console

Si tout a fonctionné correctement alors la table car doit contenir tout les utilisateurs nécessaire

## Imprimer étiquette
**⚠️ Ne passer à cette étape qu'après avoir ajouter les données à la base de données**

Toute les informations se trouve sur ce git-hub dans le fichier `doc-imprimante.md` (en cas de problème demander à Chapuis Dario) : https://github.com/Thex-Thex/QL-Brother-label-print

## Qr-Code admin
Les Qr-Code admin sont utilisé pour ajouter des bonus à un utilisateur. Il y en a un par bonus, il faut donc les donner aux chef de chaque section

### Imprimer
Les Qr-Code admin peuvent être imprimer par une imprimante normale. Tout les Qr-Code sont disponible dans le répertoire partagé et ne doivent pas être changer chaque année.

### Utilisation du Qr-Code
1. Scannez un qr code admin
2. Sur le site sélectionner la section
3. Scannez les personnes qui doivent obtenir les bonus


