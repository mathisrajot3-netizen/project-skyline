# PROJECT SKYLINE — prototype 0.1

## Contenu
- `index.html` : scène 3D et commandes tactiles / Gamepad API
- `manifest.webmanifest` : configuration installable
- `sw.js` : cache de base pour le mode hors ligne

## Tester sur Android
1. Héberge ces fichiers sur un site HTTPS (par exemple GitHub Pages).
2. Ouvre l'adresse dans Chrome sur ton Samsung S22.
3. Menu ⋮ > « Installer l'application » ou « Ajouter à l'écran d'accueil ».
4. Pour la manette : associe la DualShock 4 dans les paramètres Bluetooth Android, puis ouvre le simulateur et appuie sur une touche de la manette.

## Commandes du prototype
- Joystick tactile ou stick gauche : roulis / tangage.
- Gâchettes L2/R2 : réduire / augmenter la puissance (sur les manettes reconnues par le navigateur).
- Bouton « Puissance + » : augmenter la puissance.
- « Vue cockpit » : bascule de caméra.
- « Réinitialiser » : remet l'avion à son état initial.

## Limites importantes
Ceci est un prototype graphique de démonstration, pas un modèle de vol certifié ni une simulation aéronautique fidèle. L'avion et les instruments sont simplifiés. La scène utilise Three.js depuis un CDN : la première ouverture nécessite Internet. La compatibilité Gamepad dépend du navigateur et du contrôleur.
