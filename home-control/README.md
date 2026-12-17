# Maison : télécommande Home Assistant pour iPhone

Une web app en un seul fichier qui affiche tes lumières, prises, volets et chauffages Home Assistant,
rangés par étage et par pièce. Elle s'ajoute à l'écran d'accueil de l'iPhone comme une vraie app.

- **Appui court** sur une tuile : allume ou éteint. Ouvre ou ferme un volet. Ouvre le thermostat.
- **Appui long** : détails (luminosité, position du volet, consigne de chauffage, mode).
- Les lignes du haut allument ou éteignent toutes les lumières, ou un étage entier, et le chauffage.
- Les étages, les pièces et les températures viennent directement de Home Assistant.
  Rien à configurer : range tes appareils dans des pièces et des étages dans HA, et l'app suit.
- Mises à jour en temps réel (WebSocket). Reconnexion automatique quand tu rouvres l'app.

## Installation (5 minutes)

1. **Copie les fichiers dans Home Assistant**, dans le dossier `/config/www/maison/` :
   `index.html`, `manifest.webmanifest`, `icon-180.png`, `icon-512.png`.
   Le plus simple est le module complémentaire **Studio Code Server** ou **File editor**
   (Paramètres → Modules complémentaires), ou **Samba share** depuis un ordinateur.
   Si le dossier `www` n'existait pas, redémarre Home Assistant une fois.
2. **Crée un jeton** : dans HA, clique sur ton profil (en bas à gauche) → onglet **Sécurité** →
   **Jetons d'accès longue durée** → **Créer un jeton**. Copie-le.
3. **Sur l'iPhone, ouvre Safari** à l'adresse
   `http://homeassistant.local:8123/local/maison/index.html`
   (ou avec l'adresse IP de ton HA, par exemple `http://192.168.1.20:8123/local/maison/index.html`).
4. Colle le jeton et touche **Se connecter**.
5. **Partager → Sur l'écran d'accueil**. C'est fini.

Depuis l'extérieur de la maison : si tu as Home Assistant Cloud (Nabu Casa) ou un accès https,
ouvre la même page via cette adresse (`https://…/local/maison/index.html`) et ajoute-la aussi à l'écran d'accueil.

Le bouton **Essayer en mode démo** montre l'app avec une fausse maison, sans rien connecter.

## Bon à savoir

- Le jeton est stocké seulement dans Safari, sur ton téléphone. Il n'est jamais dans les fichiers.
  Les fichiers de `/local/` sont publics sur ton réseau, donc n'y mets jamais de jeton.
- Un appareil sans pièce apparaît dans « Sans pièce ». Assigne-lui une pièce dans HA.
- Pour cacher un appareil inutile : appui long → « Masquer cet appareil ». Pour le réafficher : bouton d'état en haut à droite.
- Il faut un compte **administrateur** HA pour lire les pièces et les étages.
  Avec un compte non admin, tout s'affiche dans « Sans pièce ».
