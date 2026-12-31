# PROJECT SKYLINE — Build 0.4

## Installation
Remplacer les fichiers du dépôt GitHub Pages par `index.html`, `manifest.webmanifest` et `sw.js`. Garder les trois fichiers à la racine.

## Commandes DualShock 4
- Stick gauche : roulis et tangage.
- L2/R2 : diminuer/augmenter la puissance (moteur en marche).
- Triangle puis Carré rapidement : démarrer ou arrêter le moteur.
- Bouton INSTRUMENTS : afficher/masquer les instruments.
- Bouton VUE COCKPIT : basculer entre les caméras.
- RESET : remettre l'avion à son état initial.

Le combo moteur doit être effectué dans un délai d'environ 1,2 seconde. La numérotation des boutons dépend de la manière dont le navigateur expose la manette; la correspondance standard Gamepad API est utilisée.

## Changements
- Suppression du joystick tactile de l'interface : commandes de vol centrées sur la manette.
- Interface allégée et panneau instruments masqué par défaut.
- Démarrage/arrêt moteur par séquence Triangle puis Carré.
- Commandes neutres stabilisées : pas de virage automatique lorsque le manche est au neutre.
- Zone morte et courbe progressive pour les axes de la manette.
- Arbres déplacés hors de la zone de piste et de ses abords immédiats.
- Ajout d'un tableau de bord 3D élémentaire dans la vue cockpit.
- Ajout d'un avertissement de décrochage et d'une séquence de fin de vol en cas d'impact/sortie de zone.

## Limites
Ce prototype reste expérimental. Le modèle de vol n'est pas certifié et n'est pas encore une simulation aérodynamique fidèle. La scène est 3D mais l'avion est encore construit avec des géométries simples. Le cockpit ajouté est une première ébauche, pas un intérieur photoréaliste. Les collisions, dommages, météo, navigation réelle, ATC et plusieurs appareils restent à développer. La cinématique d'incident est une transition visuelle non graphique, pas une simulation de crash détaillée.
