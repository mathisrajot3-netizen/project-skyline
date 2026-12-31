# PROJECT SKYLINE — C172 Prototype 0.6

## Mise en ligne
Remplacer les fichiers du dépôt GitHub Pages par `index.html`, `manifest.webmanifest` et `sw.js` à la racine. Le navigateur doit être connecté pour charger Three.js depuis jsDelivr.

## Commandes
- DualShock 4 : stick gauche = roulis/tangage; stick droit horizontal = direction au sol; L2/R2 = puissance; bouton Rond = frein de parking.
- Démarrage/arrêt : appuyer brièvement sur Triangle puis Carré.
- Clavier : flèches/WASD pour axes; Q/E pour puissance.
- Interface tactile : ouvrir les instruments, changer la caméra et réinitialiser.

## Ce qui a changé
- Modèle C172 reconstruit avec proportions de référence approximatives, ailes hautes, jambes de train, haubans, cabine vitrée, tableau de bord analogique et sièges.
- Caméra cockpit repositionnée vers l'avant à hauteur des yeux; extérieur en caméra de poursuite.
- Commandes filtrées et plus progressives, direction au sol séparée, frein de parking, modèle de vol de jeu avec inertie verticale et avertissement de décrochage.
- Végétation exclue de la piste, du taxiway, du parking et de l'approche proche.
- Interface réduite et instruments sur panneau séparé.

## Limites
Ce n'est pas encore un modèle 3D photoréaliste ni un modèle aérodynamique exact. Le C172 est recréé par géométrie procédurale, sans maillage professionnel texturé. La simulation est un modèle de jeu expérimental et ne doit pas servir à apprendre ou pratiquer le pilotage réel. Les axes et gâchettes Gamepad API peuvent varier selon le navigateur et la manette; tester sur l'appareil réel.
