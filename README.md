# L'Héritage Delannoy — page téléphone

Page compagnon de l'escape game familial *L'Héritage Delannoy*. Chaque joueur l'ouvre sur son téléphone en scannant le QR code du panneau « Téléphones » du grand écran, ou en tapant le code de la salle.

Tous les téléphones ont deux onglets communs :
- **Dossier** : les documents déjà trouvés sur le grand écran, à relire et zoomer.
- **Indices** : les indices déjà dévoilés sur le grand écran, en lecture seule.

Et chaque rôle ajoute son outil (plusieurs joueurs peuvent prendre le même rôle) :
- **Archiviste** : le carnet chiffré d'Augustin, à déchiffrer sur le téléphone.
- **Enquêteur** : la vidéo de surveillance (acte IV), image par image avec zoom.
- **Maître du jeu** (code à 4 chiffres affiché sur le grand écran) : débloquer des indices, temps, messages.

## Principes
- Cette page ne contient **ni énigme ni solution**. Tout ce qu'elle affiche est envoyé par le grand écran, qui vérifie lui-même chaque réponse.
- Connexion directe entre les appareils (WebRTC, bibliothèque [PeerJS](https://peerjs.com), licence MIT, fichier `peerjs.min.js`). Le serveur public de PeerJS ne sert qu'à mettre les appareils en relation.
- Le téléphone est un confort : sans réseau, la partie se joue entièrement sur le grand écran.

## Publication
Réglages du dépôt › Pages › Source : *Deploy from a branch*, branche `main`, dossier `/ (root)`.
Adresse : https://dondon59.github.io/escape-delannoy-mobile/
