# ⚠️ ATTENTION !!!

**Il est déconseillé d'utiliser le code du serveur de montage et de streaming l'état actuelle, car il est sujet à des crashs au moment de l'upload de la vidéo sur le FTP**

**Il faut également changer le début des vidéo car le changement de caméra se remarque au début de l'enregistrement**

# Matériel sur le circuit
Sur le circuit il y a plusieurs matériels nécessaires

|Quantité|Matériel|Utilité|
|--------|--------|-------|
|1x|Routeur|Permet de connecter le matériel du serveur de montage et de streaming et le matériel des électroniciens sur un même réseau et les connecter à internet|
|4x|Webcam|Caméras utilisés sur le circuit|
|1x|NUC|Équipé d'un windows 11 il est le serveur sur lequel tout ce passe pour le montage automatique et la diffusion en live de la course|
|1x|Docking|Utilisé pour raccorder toutes les caméras au NUC|
|4x|Rallonges USB|Pour relier les caméras sur la docking et sur le NUC|
|2x|Trépieds|Pour positionner une partie des caméras, les autres sont positionnées avec des pinces des Automaticiens|

# Serveur de montage et de stream

## Création de l'environnement
1. Installer un PC avec un Windows 11
2. Attribuer une adresse IP fixe à l'ordinateur
3. Installer [OBS Studio](https://obsproject.com/fr/download)
4. Installer python 3.9
5. Dans les paramètres du pare-feu, ouvrir le port 80 en entrée et en sorti. A noter que sur Windows 11 il est ouvert par défaut

## Configuration d'OBS
1. Dans Paramètres, Sortie, Enregistrement, changer le chemin d'enregistrement en `C:\USERS\Admin\Videos`
2. Dans Paramètres, Stream (flux), changer le service en **YouTube - RTMPS**, puis cliquer sur **Utiliser une clé de stream** et ajouter la clé RMTPS récupérée depuis gestionnaire de live de YouTube
3. Dans Outils, Paramètres du serveur WebSocket, cocher la case **Activer le serveur WebSocket** et vérifier que le port est le **4455**
4. Créer une scène par secteur de la course, nommés de 1 - nombre de secteurs de course
5. Créer une scène nommée "**global**" qui correspond à la scène diffusée en live lorsqu'il n'y a pas de courses
6. Pour chaque scène ajouté un **Périphérique de capture vidéo** qui correspond à une caméra et pensant à y activer le son

## Création de l'environnement python
1. Dans File, settings, Project, Python Interpreter, cliquer **Add Interpreter**, **Add local interpreter**, sélectionner **Virtual environnement**
2. Sous environnement sélectionner **New**
3. Location: `video/venv/`

## Configuration pour lancement avec PyCharm
1. Dans **Editer les configuration** cliquer **+**
2. Sélectionner **FastAPI**
3. Renommer la configuration par `Run`
4. Sélectionner le **Application file** qui est `/video/main.py`
5. Configurer les **Uvicorn options** avec `--reload --host <adresse ip attribué au pc> --port 80`
6. Configurer le  **Working directory** qui est `/video`
7. Configurer le **Python Interpreter** qui est le nouvel interpréteur créé

## Installation des librairies
1. Dans PyCharm, ouvrir le terminal et faire `cd /video`
2. Lancer la commande `pip install fastapi uvicorn python-dotenv obsws-python requests`

## Ajout d'un dotENV
[Documentation pour les dotEnv en python](https://www.python-engineer.com/posts/dotenv-python/)

Ajouter le dotENV dans le dossier `/video`
|Nom|Valeur|
|---|---|
|SECTION_NAME|`<Section qui est autorisée à ajouter des course>`|
|SECTION_PASSWORD|`<mot de passe de la section>`|
|API_URL|https://gp.divtec.ch/api/|
|FTP_URL|`<url du ftp où déposer les vidéos>`|
|FTP_DIRECTORY_PATH|`<dossier ou enregistrer les vidéos, laisser vide si c'est à la racine>`|
|FTP_USERNAME|`<utilisateur pour le FTP>`|
|FTP_PASSWORD|`<mot de passe de l'utilisateur`>|
|VIDEO_URL|https://cpp.ch/videos/courses/|
|OBS_URL|localhost|
|OBS_PORT|4455|
|OBS_PASSWORD|`<mot de passe qui se trouve sur OBS dans Outils, Paramètres du serveur WebSocket, Paramètres du serveur, **Afficher les informations de connexion**, **Mot de passe serveur**>`|

## Configuration du fichier Run
1. Ouvrir le fichier run.ps1
2. Modifier la première ligne du fichier avec `cd <emplacement du dossier qui contient l'exe d'OBS>`
3. Modifier la troisième ligne avec `cd <emplacement du dépot>\2023-CCH-PO-Circuit-et-API\video\venv\`
4. Modifier la dernière ligne avec `--reload --host <adresse ip attribué au pc> --port 80`

## Démarrage automatique
1. Ouvrir le planificateur de tâches
2. Créer une nouvelle tâche planifiée nommée `Run`
3. Dans Général, cocher la case **Exécuter avec les autorisations maximales**
4. Dans déclencheurs, ajouter un nouveau déclencheur **Au démarrage** et reporter la tâche pendant 1 minute
5. Dans Actions, ajouter une nouvelle action **Démarrer un programme**, Dans le champs **Programme/script :** entrer `cmd.exe` et ajouter l'argument `/k <Chemin du fichier run.ps1>`






