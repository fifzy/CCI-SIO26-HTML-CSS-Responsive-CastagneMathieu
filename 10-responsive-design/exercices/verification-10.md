# Vérification 10 : rendre une page utilisable sur ordinateur et smartphone

Objectif : 4 colonnes au-dessus de 900px, 2 colonnes de 601px à 900px, 1 colonne jusqu'à 600px.

## Erreurs trouvées

| # | Fichier | Erreur | Pourquoi c'est un problème | Correction |
|---|---|---|---|---|
| 1 | HTML | `<meta name="viewport" content="width=1024">` | Le smartphone affiche une page de 1024px, puis la réduit pour la faire tenir à l'écran. Tout devient minuscule et les media queries `max-width: 600px` ne s'appliquent jamais. | `width=device-width, initial-scale=1` |
| 2 | CSS | `@media (max-width: 600)` | Il manque l'unité. La règle est invalide et le navigateur l'ignore, donc la grille ne passe jamais à 1 colonne. | `600px` |
| 3 | CSS | `.catalogue { width: 1100px; }` | Une largeur fixe plus grande que l'écran provoque un défilement horizontal. | `max-width: 1100px` |
| 4 | CSS | `grid-template-columns: repeat(4, 250px)` | Les colonnes sont fixes : 4 × 250 + 3 × 20 = 1060px, quelle que soit la largeur de l'écran. | `repeat(4, 1fr)` |
| 5 | CSS | `.article img { width: 250px; }` | L'image garde 250px même dans une colonne plus étroite. Elle déborde de sa carte. | `width: 100%; height: auto;` |
| 6 | CSS | `.entete { padding: 0 50px; }` | Ce n'est pas une vraie erreur, mais sur 320px il ne reste que 220px pour le titre. | Réduit à `0 15px` sous 600px (amélioration) |

Améliorations ajoutées :

- `padding: 0 10px` sur `.catalogue` pour que les cartes ne collent pas aux bords sur smartphone ;
- `display: block` sur les images pour supprimer l'espace sous l'image.

## Logique des plages

- Base : `repeat(4, 1fr)`, donc 4 colonnes au-dessus de 900px.
- `@media (min-width: 601px) and (max-width: 900px)` : 2 colonnes.
- `@media (max-width: 600px)` : 1 colonne.

Les deux media queries se suivent (600 / 601) sans trou ni chevauchement, et chaque plage de la consigne a sa règle.

## Tests effectués

Mode appareil des outils de développement.

| Largeur | Colonnes attendues | Colonnes observées | Défilement horizontal |
|---|---|---|---|
| 320px | 1 | 1 | non |
| 600px | 1 | 1 | non |
| 601px | 2 | 2 | non |
| 768px | 2 | 2 | non |
| 900px | 2 | 2 | non |
| 901px | 4 | 4 | non |
| 1280px | 4 | 4 (centré, 1120px max padding compris) | non |
