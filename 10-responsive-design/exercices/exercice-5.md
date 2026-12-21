# Exercice 5 : page responsive d'une association

Association choisie : **AnthroTales Events**, ASBL belge qui organise chaque année une convention furry. La page présente la deuxième édition, AnthroTales 2, du 13 au 17 mai 2027 à Gosselies.

Fichiers : `exercice-5/index.html`, `exercice-5/style.css` et `exercice-5/att2.avif` (illustration officielle d'ATT2, format 1024 × 683).

## Respect des consignes

| # | Consigne | Comment je l'ai respectée |
|---|---|---|
| 1 | HTML5 sémantique | `header` avec `nav` de 4 liens, `main` avec deux `section`, `footer`. Titres hiérarchisés : `h1`, `h2` par section, `h3` par carte. |
| 2 | `meta viewport` | `<meta name="viewport" content="width=device-width, initial-scale=1">` |
| 3 | Image + texte | Empilés sous 900px, côte à côte à partir de 900px. |
| 4 | Grille de 6 cartes | `.grille` en CSS Grid : 1, 2 puis 3 colonnes. |
| 5 | Largeurs fluides | Aucune largeur fixe en `px` sur les blocs. Seul `max-width: 1200px` limite la page sur très grand écran. Images en `max-width: 100%`. |
| 6 | Au moins 2 points de rupture | 600px et 900px. |
| 7 | Aucun défilement de 320 à 1440px | Vérifié avec `scrollWidth` (voir tests). |
| 8 | Mobile first | Styles de base pour petit écran, puis `@media (min-width: ...)`. |

## Choix des points de rupture

### 600px : passage tablette

En dessous de 600px, l'écran est trop étroit pour mettre quoi que ce soit côte à côte : le menu en ligne passerait sur deux lignes de façon bancale, et deux cartes côte à côte feraient moins de 270px chacune. Tout reste donc en une colonne.

À partir de 600px, il y a assez de place pour :

- un menu horizontal : « Accueil », « La convention », « Inscriptions » et « Contact » tiennent sur une ligne ;
- deux cartes côte à côte, qui restent lisibles.

### 900px : passage ordinateur

Entre 600 et 899px, l'image côte à côte avec le texte serait trop petite : avec la moitié de la largeur, l'illustration ferait moins de 400px et le texte serait coincé dans une colonne étroite. Elle reste donc au-dessus du texte.

À partir de 900px, chaque moitié dispose d'environ 430px : l'image reste lisible et le texte forme un bloc équilibré à côté. Trois cartes de front font environ 270px chacune, comme deux cartes à 600px.

## Explication des règles `@media`

### Styles de base (sans media query) : moins de 600px

- `.menu` en `flex-direction: column` : un lien par ligne, faciles à toucher au doigt.
- `.presentation` en `flex-direction: column` : image au-dessus du texte.
- `.grille` en `grid-template-columns: 1fr` : une carte par ligne.
- padding réduit à 16px dans le bandeau, la page et le pied pour garder de la place.

### `@media (min-width: 600px)`

S'applique quand la fenêtre fait **600px ou plus**.

```css
@media (min-width: 600px) {
    .entete {
        padding: 20px 32px;
    }
    .menu {
        flex-direction: row;
        flex-wrap: wrap;
        gap: 24px;
    }
    .grille {
        grid-template-columns: repeat(2, 1fr);
    }
}
```

- Le bandeau prend un peu plus d'air.
- Le menu passe en ligne. `flex-wrap: wrap` reste une sécurité si un lien ne tient plus.
- La grille passe à 2 colonnes égales.

### `@media (min-width: 900px)`

S'applique quand la fenêtre fait **900px ou plus**. Les règles de la media query 600px restent actives : celle-ci ne fait qu'ajouter des changements.

```css
@media (min-width: 900px) {
    .presentation {
        flex-direction: row;
        align-items: center;
    }
    .presentation-image,
    .presentation-texte {
        flex: 1;
        min-width: 0;
    }
    .grille {
        grid-template-columns: repeat(3, 1fr);
    }
}
```

- `.presentation` passe en ligne : image à gauche, texte à droite, centrés verticalement.
- `flex: 1` donne la même largeur à l'image et au texte.
- `min-width: 0` autorise les deux blocs à rétrécir en dessous de la taille de leur contenu. Sans cette ligne, l'image (1024px de large) refusait de rétrécir et la page débordait entre 900 et 1024px. J'ai repéré ce problème pendant les tests.
- La grille passe à 3 colonnes.

## Tests

Firefox, mode appareil. À chaque largeur, j'ai comparé `document.documentElement.scrollWidth` à la largeur de l'écran.

| Largeur | Menu | Présentation | Cartes | `scrollWidth` | Défilement horizontal | Constat |
|---|---|---|---|---|---|---|
| 320px | vertical | image au-dessus | 1 colonne | 320 | non | Tout est lisible, l'image tient dans l'écran sans déformation. |
| 375px | vertical | image au-dessus | 1 colonne | 375 | non | Identique à 320px, un peu plus aéré. |
| 768px | horizontal | image au-dessus | 2 colonnes | 768 | non | Le menu tient sur une ligne, l'image est grande et nette. |
| 1024px | horizontal | côte à côte | 3 colonnes | 1024 | non | Image et texte équilibrés, 2 lignes de 3 cartes. |
| 1440px | horizontal | côte à côte | 3 colonnes | 1440 | non | La page est limitée à 1200px et centrée, les lignes de texte ne sont pas trop longues. |

J'ai aussi testé les limites des points de rupture : 599px (1 colonne, menu vertical), 600px (2 colonnes, menu horizontal), 899px (image au-dessus) et 900px (côte à côte).