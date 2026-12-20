# 🎯 Potes Sync

App de soirée multijoueur : **chacun sur son appareil**, un seul code de salon.

## Jouer
1. Ouvre la page (GitHub Pages) sur ton appareil
2. **Créer un salon** → un code à 4 caractères s'affiche
3. Tes potes ouvrent le même lien → **Rejoindre** → tapent le code
4. Votez en secret à « Qui de nous… ? » et révélez les résultats en même temps !

⚠️ Nécessite internet. Fonctionne sur tablette et téléphone.

## Technique
- Fichier unique `index.html`, sans build, sans serveur
- Connexions pair-à-pair via [PeerJS](https://peerjs.com) (serveur de signalisation public + WebRTC)
