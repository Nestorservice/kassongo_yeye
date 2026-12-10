# Kassongo Run — jeu web

Jeu d’arcade en 2D sur Canvas : aidez un phacochère à échapper à un lion dans la savane. Sautez au-dessus des obstacles et utilisez le second appui en l’air pour prolonger votre saut. Le menu affiche le meilleur score local et permet de couper le son.

## Jouer en local

Depuis la racine, servez les fichiers avec un serveur statique, par exemple `python -m http.server 8000`, puis ouvrez `http://localhost:8000`. Le jeu charge des modules JavaScript : servez le dossier en HTTP plutôt que d’ouvrir le fichier HTML directement. Aucun script npm ou build Babel n’est fourni dans ce dépôt.

## Structure

- `index.html` et `style.css` : menu, Canvas, tableau de bord et styles.
- `game.js` et `engine.js` : état du jeu, environnement, contrôles et logique du moteur.
- Les sprites, décors et sons sont à la racine.

Le dépôt constitue la version web ; il ne fournit pas de paquet Android publié.
