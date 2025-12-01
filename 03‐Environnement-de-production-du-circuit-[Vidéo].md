# Serveur de montage et de stream
## Création de l'environnement
1. Installer un PC avec un Windows 11
2. Attribuer une adresse IP fixe à l'ordinateur
3. Installer [OBS Studio](https://obsproject.com/fr/download)
4. Installer python 3.9

## Configuration d'OBS
1. Dans Paramètres, Sortie, Enregistrement, changer le chemin d'enregistrement en `C:\USERS\Admin\Videos`
2. Dans Paramètres, Stream (flux), changer le service en **YouTube - RTMPS**, puis cliquer sur **Utiliser une clé de stream** et ajouter la clé RMTPS récupérée depuis gestionnaire de live de YouTube
3. Dans Outils, Paramètres du serveur WebSocket, cocher la case **Activer le serveur WebSocket** et vérifier que le port est le **4455**
4. Créer une scène par secteur de la course, nommés de 1 - nombre de secteurs de course
5. Créer une scène nommée "**global**" qui correspond à la scène diffusée en live lorsqu'il n'y a pas de courses
6. Pour chaque scène ajouté un **Périphérique de capture vidéo** qui correspond à une caméra et pensant à y activer le son

# Programme de gestion du circuit
Le lien du github :
https://github.com/divtec-cejef/2025-JRA-PO-Gestion-course