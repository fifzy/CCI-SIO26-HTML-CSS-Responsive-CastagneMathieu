# Exercice 3 : utiliser les media queries

Fichier créé : `style-responsive.css`, copie de `style-fluide.css` à laquelle j'ai ajouté une media query. `index.html` pointe maintenant vers ce fichier.

## Point de rupture choisi : 600px

Sous 600px (600px inclus), le menu passe en colonne, les cartes s'empilent en pleine largeur et le padding du bandeau et du pied est réduit.

## Comment je l'ai trouvé

En mode appareil de Firefox, j'ai réduit la largeur à partir de 1024px par paliers de 50px, puis plus finement, en observant les cartes, le menu et le bandeau.

| Largeur | Ce que j'ai observé |
|---|---|
| 1024px à 850px | 3 cartes par ligne, menu sur une ligne : la mise en page convient. |
| entre 850px et 800px | La troisième carte descend seule sur une deuxième ligne et s'étire sur toute la largeur. Par le calcul : 3 × 250px + 2 × 20px d'espace + 2 × 16px de padding = 822px. |
| de 800px à 600px | 2 cartes côte à côte, puis la troisième en dessous. C'est un peu déséquilibré, mais les cartes restent lisibles. |
| sous 600px | Deux cartes côte à côte deviennent trop étroites, et les 40px de padding du bandeau prennent trop de place sur un petit écran. |

J'ai hésité entre deux points de rupture :

- **vers 820px**, dès que la troisième carte descend : on évite le « 2 + 1 », mais des cartes en pleine largeur à 800px sont trop larges ;
- **600px** : on garde 2 cartes côte à côte sur tablette, et on empile seulement quand elles deviennent trop étroites.

J'ai choisi 600px : c'est à cette largeur que la mise en page ne convient plus vraiment pour un écran de téléphone.

## La media query

```css
@media (max-width: 600px) {
    .bandeau,
    .pied {
        padding: 12px 16px;
    }
    .menu {
        flex-direction: column;
        gap: 8px;
    }
    .carte {
        flex: 1 1 100%;
    }
}
```

### Syntaxe expliquée

- `@media` : début d'une règle conditionnelle. Les règles à l'intérieur des accolades ne s'appliquent que si la condition est vraie.
- `(max-width: 600px)` : la condition. Elle est vraie quand la fenêtre fait **600px ou moins**. L'unité `px` est obligatoire, sinon la règle est ignorée.
- La media query est placée **à la fin** du fichier : comme elle cible les mêmes sélecteurs que les règles de base, elle doit venir après pour les remplacer (cascade).
- Seules les propriétés qui changent sont redéfinies. Le reste (couleurs, bordures, `flex-wrap`) vient des règles de base.

### Rôle de chaque règle

| Règle | Effet sous 600px |
|---|---|
| `.bandeau, .pied { padding: 12px 16px; }` | Marges internes réduites : 16px sur les côtés au lieu de 40px. |
| `.menu { flex-direction: column; }` | Les liens s'affichent les uns sous les autres au lieu de côte à côte. |
| `.menu { gap: 8px; }` | Espace réduit entre les liens, 24px étant trop aéré en vertical. |
| `.carte { flex: 1 1 100%; }` | La taille idéale d'une carte devient 100 % de la ligne : une carte par ligne. |

## Tests

| Largeur | Menu | Cartes | Défilement horizontal |
|---|---|---|---|
| 601px | horizontal | 2 côte à côte, la troisième en dessous | non |
| 600px | vertical | empilées en pleine largeur | non |
| 320px | vertical | empilées en pleine largeur | non |