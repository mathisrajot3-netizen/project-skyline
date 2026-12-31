# PROJECT SKYLINE — Foundation 0.5

## Installation
Décompressez l'archive et placez `index.html`, `manifest.webmanifest` et `sw.js` à la racine du dépôt GitHub Pages. Publiez puis ouvrez le site en HTTPS. Three.js est chargé depuis jsDelivr : une connexion internet est requise au premier chargement.

## Contrôles
- DualShock 4 : stick gauche = roulis/tangage; L2 diminue la puissance; R2 augmente la puissance.
- Démarrage/arrêt moteur : toucher Triangle puis Carré dans cet ordre.
- Clavier : flèches ou WASD pour les axes; Q/E pour puissance; espace pour frein.
- Interface tactile : instruments, caméra, reset; aucun joystick tactile de pilotage.

## Contenu
- Scène Three.js construite à neuf.
- Cessna 172 stylisé en 3D, piste, taxiway, apron, bâtiments et végétation placée hors de la zone de piste.
- Départ stationné, moteur arrêté, vitesse et puissance nulles.
- Deux réglages de sensibilité (débutant/réaliste), pages Vol/Nav/Systèmes, vue extérieure et vue cockpit d'aperçu.
- Indication de décrochage et écran de fin de vol non graphique.

## Limites honnêtes
Ceci est une nouvelle fondation de prototype, pas un simulateur certifié ni une reproduction de Microsoft Flight Simulator ou FlightRadar. Le C172 est un modèle géométrique stylisé, le cockpit est rudimentaire, les performances de vol sont simplifiées et les données de navigation sont fictives. Les combinaisons de boutons et gâchettes dépendent du mapping Gamepad API du navigateur et doivent être testées sur la manette réelle. Le projet n'a pas été testé sur tous les téléphones et navigateurs.
