# PROJECT SKYLINE — Prototype 0.2

## Fichiers
- `index.html` : interface, scène de démonstration, commandes et logique de simulation simplifiée.
- `manifest.webmanifest` : métadonnées d'installation de l'application web.
- `sw.js` : cache de base pour le fonctionnement PWA.

## Mise en ligne sur GitHub Pages
1. Décompresser l'archive.
2. Mettre les trois fichiers à la racine du dépôt GitHub Pages.
3. Vérifier que le fichier principal s'appelle exactement `index.html`.
4. Dans GitHub : Settings → Pages → sélectionner la branche et le dossier racine.
5. Ouvrir l'adresse HTTPS du site.

## Commandes
- Manette compatible Gamepad API : stick gauche pour inclinaison/tangage; gâchettes analogiques L2/R2 pour diminuer/augmenter la puissance lorsque le navigateur les expose comme boutons 6/7.
- Clavier : flèches ou WASD pour les axes; Q/E pour la puissance.
- Téléphone/tablette : boutons tactiles affichés sous la scène.
- Les onglets VOL, NAVIGATION et SYSTÈMES changent la page d'instruments.

## Limites importantes de la version 0.2
Cette version est un prototype d'interface et de commandes, pas un simulateur aéronautique réaliste. Le modèle de vol est volontairement très simplifié; la scène est une illustration 2D en canvas, et la vue cockpit est un aperçu graphique. Les données d'aéroport/navigation sont des exemples et ne sont pas connectées à des données réelles. La radio ATC, la météo, le terrain mondial, les cockpits 3D détaillés, les qualifications complètes par avion et la flotte multi-appareils restent à développer.

La compatibilité des manettes dépend du navigateur et de la manière dont le système expose les axes et gâchettes. Les gâchettes peuvent nécessiter un réglage spécifique selon le contrôleur. Le service worker met en cache les fichiers de base; les futures ressources externes devront être gérées séparément.

## Développement conseillé ensuite
1. Valider les commandes de la DualShock 4 sur chaque navigateur cible.
2. Remplacer la scène de démonstration par un environnement 3D et un modèle Cessna 172 dédié.
3. Construire un modèle de vol documenté et testable.
4. Ajouter une vraie page de navigation et des données d'aérodromes fiables.
5. Ajouter les modules de formation et de progression par avion.
6. Ajouter l'ATC et les systèmes avioniques par étapes.
