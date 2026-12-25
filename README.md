# L'Héritage Delannoy — page téléphone

Page compagnon de l'escape game familial *L'Héritage Delannoy*. Chaque joueur l'ouvre sur son téléphone en scannant le QR code du panneau « Téléphones » du grand écran, ou en tapant le code de la salle.

Tous les appareils (téléphones et tablettes) ont trois onglets communs :
- **Dossier** : les documents déjà trouvés sur le grand écran, à relire et zoomer.
- **Indices** : les indices déjà dévoilés sur le grand écran, en lecture seule.
- **Tableau** : le tableau d'enquête commun, où chacun ajoute ses notes.

Chaque rôle ajoute son outil (plusieurs joueurs peuvent prendre le même rôle, et on peut en changer à tout moment) :
- **Archiviste** : le carnet chiffré d'Augustin, à déchiffrer sur l'appareil.
- **Enquêteur** : la vidéo de surveillance (acte IV), image par image avec zoom.
- **Cartographe** : cartes de France, d'Europe et du monde, avec repères numérotés et itinéraire.
- **Technicien** : une copie, en lecture seule, des écrans de la tablette du jeu.
- **Greffier** : le tableau d'enquête, qu'il range (épingler, retirer).
- **Maître du jeu** (code à 4 chiffres affiché sur le grand écran) : débloquer des indices, temps, messages.

Partout, le bouton **📺 Montrer à l'écran** affiche la trouvaille sur le grand écran pour toute l'équipe (fermeture d'un clic ou avec Échap).

## Quitter et effacer
- **Quitter la partie** (bas de page) : l'appareil se déconnecte et efface ce qu'il avait gardé.
- Sur le grand écran, panneau « Téléphones » : **Retirer** un joueur, ou **Terminer la partie et effacer les données** (appareils déconnectés et vidés, tableau, repères, prénoms et sauvegarde effacés). Le même bouton est proposé à la fin de l'acte IV.
- Rien n'est conservé en ligne : les échanges passent directement entre les appareils.

## Principes
- Cette page ne contient **ni énigme ni solution**. Tout ce qu'elle affiche est envoyé par le grand écran, qui vérifie lui-même chaque réponse.
- Connexion directe entre les appareils (WebRTC, bibliothèque [PeerJS](https://peerjs.com), licence MIT, fichier `peerjs.min.js`). Le serveur public de PeerJS ne sert qu'à mettre les appareils en relation.
- Le téléphone est un confort : sans réseau, la partie se joue entièrement sur le grand écran.

## Publication
Réglages du dépôt › Pages › Source : *Deploy from a branch*, branche `main`, dossier `/ (root)`.
Adresse : https://dondon59.github.io/escape-delannoy-mobile/
