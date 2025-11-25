# Créer de nouvelle étiquette et mettre à jour la base de données
**⚠️ Les actions suivantes doivent être fait sur google spreedsheet en non sur excel qui est moins personnalisable**

## Trouver les informations
Pour récupérer les informations des nouvelles étiquettes et pour remplir la base de donnée avec de nouveau utilisateur il faut aller sur la google spreedsheet d’exemple (le lien n'est pas dans le github car il y a des mots de passe dessus).

Une fois dessus il faut aller sur la feuille "création-NEW-données".

## Mettre à jour les mots de passe
Il faut ensuite remplir le premier champ password avec cette formule "=ALEA.ENTRE.BORNES(1000;9999)" puis étendre la case sur toute la colonne (C'est normal si le hash ne marche plus).

Une fois que toute la colonne des passwords est randomisé sélectionner la colonne en entier est copier là puis faite "ctrl" + "maj" + "V" pour ne coller que les données. Si tout à bien fonctionner les cases password ne devrait plus contenir de formule, les mot de passe devrait avoir changé et le hash devrait fonctionner (si ce n'est pas le cas mettez à jour la feuille, si ce n'est toujours pas bon, refaite les étapes précédentes).

## Créer la nouvelle feuille de donnée
Quand toute les données sont prêtes faire "ctrl" + "A" sur l'une des cases du tableau afin de le sélectionner en entier et copier là. Créer alors une nouvelle feuille et appeler là : "PO-année". Dans cette nouvelle feuille faite "ctrl" + "maj" + "V" pour ne coller que les données.

Si tout à correctement fonctionner vous avez donc une nouvelle feuille avec un tableau avec uniquement des données et aucune formule.

## Préparer les étiquettes
Pour préparer les étiquettes il faut dupliquer la feuille récemment créer et ne garder que les colonnes "lien", "query_id" et "password". Une fois qu'il ne reste que ces trois colonnes dans le document, quel sont dans l'ordre donnée auparavant et que le tableau se trouve tout en haut de la feuille cliquer sur "Fichier" puis "Télécharger" et enfin "Valeurs séparé par des virgules (.csv)" pour obtenir le fichier pour créer les étiquettes.

## Imprimer les étiquettes
Toute les informations se trouve sur ce git-hub (Je sais pas comment ça marche donc demander à Chapuis Dario) : https://github.com/Thex-Thex/QL-Brother-label-print

## Mettre les données dans la base de données
Copiez toute les données de la colonne "SQL Script" présente sur la feuille "PO-année" dans un fichier texte présent seul dans un dossier. Puis renommez ce dernier "input.sql".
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
Lancer ce script python devrait généré un fichier "output.sql".
Vous pouvez ensuite ouvrir le fichier "output.sql"

 





