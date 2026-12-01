# Lanceur installable – CP Court

Ce dossier rend l'app du club **installable** (icône CP Court, fenêtre sans barre d'adresse).
Il ne contient aucune donnée : seulement le logo, le nom et le lien vers l'app Google.

## Mise en ligne sur GitHub Pages (≈ 10 minutes)
1. Sur github.com : **New repository** → nom `cp-court-app` → **Public** → *Create repository*.
2. **Add file → Upload files** : glissez **tout le contenu** du dossier (`index.html`, `manifest.webmanifest`, `sw.js` et le dossier `icons`) → *Commit changes*.
3. **Settings → Pages** → *Source* : **Deploy from a branch** → Branch : **main** / **(root)** → *Save*.
4. Après 1 à 2 minutes, le lanceur est en ligne à l'adresse :
   `https://VOTRE-COMPTE.github.io/cp-court-app/`

## Installer sur les appareils
- **Android (Chrome)** : ouvrez l'adresse → **Installer sur cet appareil** (ou menu ⋮ → *Installer l'application*).
- **iPhone (Safari)** : ouvrez l'adresse → Partager → **Sur l'écran d'accueil**.
- **PC (Chrome / Edge)** : icône d'installation dans la barre d'adresse.

L'icône ouvre directement l'app. Envoyez cette adresse aux membres du comité à la place de l'adresse Google.

## Si l'adresse de l'app change (nouveau déploiement)
Modifiez la ligne `var APP_URL = '…/exec';` dans `index.html` (sur GitHub : crayon ✏️ → *Commit changes*).
Les appareils déjà installés prennent la nouvelle adresse automatiquement.
