# Serveur de montage et de stream
## Création de l'environnement
1. Installer un PC avec un Windows 11
2. Attribuer une adresse IP fixe à l'ordinateur
3. Installer [OBS Studio](https://obsproject.com/fr/download)
4. Installer MediaMTX `winget install bluenviron.mediamtx`
5. Installer python 3.9
6. Installer PyCharm

## Configuration d'OBS
1. Dans Paramètres, Sortie, Enregistrement, changer le chemin d'enregistrement en `C:\USERS\Admin\Videos`
2. Dans Paramètres, Stream (flux), changer le service en **YouTube - RTMPS**, puis cliquer sur **Utiliser une clé de stream** et ajouter la clé RMTPS récupérée depuis gestionnaire de live de YouTube
3. Dans Outils, Paramètres du serveur WebSocket, cocher la case **Activer le serveur WebSocket** et vérifier que le port est le **4455**

###  Les scènes a créer
- "information-scan" : Une page qui explique qu'il faut scannez ça voiture pour commencer
- "detail-voiture" : la page internet des détails de la voiture scanné
- "animation-debut" : la vidéo de l'animation de début
- "1" : la caméra du début du circuit
- "2" : la caméra du milieu du circuit
- "3" : la caméra de l'arrivé du circuit
- "probleme-course" : la page affiché s'il y a un problème global pendant la course
- "probleme-bonus" : la page affiché s'il y a un problème avec l'envoie des bonus (dit d'appuyer sur le bouton pour remettre le compteur à 0)
- "probleme-cable" : la page affiché si la carte controller est déconnecter
- "animation-fin" : la vidéo de l'animation de fin
- "sponsor" : la page internet pour obtenir un sponsor
- "detail-course" : la page internet des détails de la course effectuer
- "classement" : le classement en fullscreen

# Programme de gestion du circuit
Le lien du github :
https://github.com/divtec-cejef/2025-JRA-PO-Gestion-course

## Fonctionnalité
Le programme s'occupe de : 
- Scan du QR-code de la voiture (récupération de l'ID)
- enregistrement de la course
- upload de la vidéo sur le ftp
- montage vidéo
- envoie des bonus pour modifier le circuit

## Mise en place
Créer un fichier .env  à la racine contenant ces champs avec leurs valeurs.
|Nom|Valeur|
|---|---|
|DB_NAME|`<Nom de la base de donnée>`|
|DB_USER|`<Nom de l'utilisateur de la base de donnée>`|
|DB_HOST|`<L'host de la base de donnée>`|
|DB_PORT|`<Le port de la base de donnée>`|
|DB_PASSWORD|`<Le mot de passe de la base de donnée>`|
|FTP_URL|https://cpp.ch/videos/courses/|
|FTP_DIRECTORY_PATH||
|FTP_USERNAME|`<Le nom d'utilisateur du FTP>`|
|FTP_PASSWORD|`<Le mot de passe du FTP>`|

Il est également possible de créer un .exe du projet en étant à la racine de celui ci et en lançant la commande :
`python -m PyInstaller --onefile main.py`

## Démarrage
Voilà les étapes à suivre pour démarrer le programme :
1. Ouvrir Google et aller sur YouTube studio puis passer au direct
2. S'assurer que l'exécutable est mis à jour en relançant la commande pour créer le .exe
3. Démarrer l’exécutable qui vient d'être créé
4. Récupérer le lien du live YouTube ou allez ici https://www.youtube.com/@sectioninformatiquedelemtp2067 et sélectionnez le direct en cours

## Fonctionnement du circuit
1. Une personne arrive pour faire la course
2. Elle scanne sa voiture 
3. Attendre la fin de la cinématique de début
4. Elle peut voir ses bonus à l’écran
5. Placer la voiture sur la zone de départ
6. Appuyer une première fois sur le buzzer pour être prêt à commencer une course
7. Attendre le compte à rebours qui se trouve sur le circuit
8. Et appuyer de nouveau sur le buzzer pour tester les réflexes
9. Une fois la course finie, récupérer le véhicule, puis appuyer sur le buzzer (le compteur devrait être à 00:00)
10. La personne peut voir les informations de sa course sur l’écran (le QR-code mène à la vidéo)

Puis recommencer pour chaque nouvelle personne souhaitant faire une course


# Crédit
Ce projet à été créer par Juillerat Nathan et Drici Rédouane.
Les animations ont été créer par Tserendorj Undarmaa.
