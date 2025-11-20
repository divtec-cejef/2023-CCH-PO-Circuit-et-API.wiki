# Créer de nouvelle étiquette et mettre à jour la base de données
**⚠️ Les actions suivantes doivent être fait sur google spreedsheet en non sur excel qui est moins personnalisable**

Pour récupérer les informations des nouvelles étiquettes et pour remplir la base de donnée avec de nouveau utilisateur il faut aller sur la google spreedsheet d’exemple (le lien n'est pas dans le github car il y a des mots de passe dessus).

Une fois dessus il faut aller sur la feuille "création-NEW-données".

Il faut ensuite remplir le premier champ password avec cette formule "=ALEA.ENTRE.BORNES(1000;9999)" puis étendre la case sur toute la colonne (C'est normal si le hash ne marche plus).

Une fois que toute la colonne des passwords est randomisé sélectionner la colonne en entier est copier là puis faite "ctrl" + "maj" + "V". Si tout à bien fonctionner les cases ne devrait plus contenir de formule et les mot de passe devrait avoir changé.

Quand toute les données sont prêtes faire "ctrl" + "A" sur l'une des cases du tableau afin de le sélectionner en entier et "ctrl" + "C"