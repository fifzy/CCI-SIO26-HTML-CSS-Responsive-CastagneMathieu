# Séance 10 : synthèse responsive design

## Le principe

Une seule page HTML, dont la mise en page s'adapte à la largeur de l'écran grâce au CSS. Objectif : aucun défilement horizontal, un texte lisible et des liens faciles à toucher, du smartphone (320px) à l'ordinateur (1440px et plus).

Trois outils :

1. la balise `meta viewport` ;
2. des largeurs fluides ;
3. des media queries.

## 1. La balise `meta viewport`

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

| Attribut | Rôle |
|---|---|
| `width=device-width` | la page prend la largeur réelle de l'écran |
| `initial-scale=1` | pas de zoom au chargement |

Sans elle, le mobile affiche la page comme sur un écran d'environ 980px puis la réduit : texte minuscule et media queries qui ne se déclenchent pas.

Erreur à éviter : `content="width=1024"` impose une largeur fixe.

## 2. Les largeurs fluides

| Fixe (à éviter pour les blocs) | Fluide |
|---|---|
| `width: 1100px` | `max-width: 1100px; width: 100%` |
| `width: 340px` | `flex: 1 1 250px` ou `1fr` en grille |
| `width: 900px; height: 300px` (image) | `max-width: 100%; height: auto` |

Unités relatives :

- `%` : relatif au parent ;
- `vw` / `vh` : relatif à la fenêtre ;
- `em` / `rem` : relatif à la taille de police ;
- `fr` : part de l'espace restant dans une grille.

À retenir :

- `max-width` plutôt que `width` : l'élément rétrécit mais ne grandit pas au-delà de la limite ;
- `height: auto` sur une image pour garder ses proportions ;
- `box-sizing: border-box` pour que le `padding` soit compris dans la largeur (sinon `width: 100%` + `padding` déborde) ;
- `flex-wrap: wrap` pour que les éléments d'un conteneur Flexbox passent à la ligne.

```css
*, *::before, *::after {
    box-sizing: border-box;
}
img {
    max-width: 100%;
    height: auto;
}
```

## 3. Les media queries

```css
@media (condition) {
    /* règles appliquées seulement si la condition est vraie */
}
```

| Condition | Signification |
|---|---|
| `(max-width: 600px)` | jusqu'à 600px inclus |
| `(min-width: 601px)` | à partir de 601px |
| `(min-width: 601px) and (max-width: 900px)` | entre 601 et 900px |

Règles :

- l'unité est obligatoire : `(max-width: 600)` est ignoré ;
- les media queries se placent après les règles de base (cascade) ;
- seules les propriétés redéfinies changent, le reste est conservé ;
- les plages ne doivent ni se chevaucher ni laisser de trou (600 / 601, pas 600 / 600).

### Mobile first

On écrit d'abord les styles du petit écran, puis on enrichit avec `min-width` :

```css
.activites {
    display: grid;
    grid-template-columns: 1fr;
    gap: 16px;
}

@media (min-width: 600px) {
    .activites {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (min-width: 900px) {
    .activites {
        grid-template-columns: repeat(3, 1fr);
    }
}
```

Avantage : le mobile charge les règles les plus simples, et la mise en page se construit par ajouts.

L'approche inverse (desktop first) part du grand écran et réduit avec `max-width`.

## 4. Choisir un point de rupture

Le point de rupture dépend du contenu, pas d'un modèle de téléphone.

1. Ouvrir le mode appareil des outils de développement (F12, puis Ctrl+Maj+M).
2. Réduire la largeur petit à petit.
3. Noter la largeur où la mise en page ne convient plus : menu qui ne tient plus sur une ligne, cartes trop étroites, texte coupé, image écrasée.
4. Placer la media query à cette largeur et adapter la mise en page en dessous.

Repères courants : environ 600px (téléphone), 768px (tablette), 1024px (petit ordinateur). Ce sont des repères, le choix se justifie par ce qu'on observe.

## 5. Tester

1. Tester les largeurs imposées : 320, 375, 768, 1024, 1440px.
2. Faire glisser la largeur lentement de 320 à 1440px en surveillant la barre de défilement horizontale.
3. Tester juste avant et juste après chaque point de rupture (599, 600, 601px).
4. Noter les résultats dans un tableau.

Exemple : tests de la page de départ (`style.css` du support commun), fenêtre redimensionnée sur ordinateur.

| Largeur | Attendu | Observé | Défilement horizontal |
|---|---|---|---|
| 320px | page lisible, tout tient dans l'écran | la page fait 1100px de large : `.page` (1100px) et `.photo` (900px) sortent de l'écran, liens du menu écrasés à 62px | oui (1100px pour 320px visibles) |
| 375px | page lisible, tout tient dans l'écran | même problème : contenu à 1100px, liens du menu à 76px | oui (1100px pour 375px visibles) |
| 768px | page lisible, tout tient dans l'écran | `.page` et `.photo` dépassent encore, le bandeau dépasse de 80px | oui (1100px pour 768px visibles) |
| 1024px | page lisible, tout tient dans l'écran | l'image tient, mais `.page` (1100px) et le bandeau dépassent | oui (1104px pour 1024px visibles) |
| 1440px | aucun défilement | le contenu tient, mais `.bandeau` et `.pied` dépassent de 80px | oui (1520px pour 1440px visibles) |

Constats :

- le défilement horizontal apparaît **à toutes les largeurs**, même à 1440px : `.bandeau` et `.pied` ont `width: 100%` plus `padding: 20px 40px`, soit 100% + 80px ;
- en dessous de 1100px, `.page` (`width: 1100px`) ajoute son propre débordement, et `.photo` (900px) en dessous de 900px ;
- les cartes ne débordent pas seules : elles sont dans un conteneur Flexbox et rétrécissent (353px au lieu de 382px) pour tenir dans les 1100px de `.page` ;
- en mode appareil (smartphone), comme `meta viewport` manque, le navigateur affiche la page sur une largeur virtuelle de 980px puis la réduit : tout devient minuscule et il reste un défilement (1100px pour 980px).

Pour trouver l'élément qui déborde, dans la console :

```js
document.querySelectorAll('*').forEach(e => {
    if (e.offsetWidth > document.documentElement.clientWidth) console.log(e);
});
```