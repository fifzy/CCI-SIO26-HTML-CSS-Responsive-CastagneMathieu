# Exercice 2 : corriger les dimensions

Fichier créé : `style-fluide.css`, copie de `style.css` dans laquelle j'ai remplacé les dimensions fixes par des dimensions fluides, sans media query.

J'ai aussi ajouté la balise viewport dans `index.html`, sinon le mode appareil affiche la page sur 980px virtuels et les tests sont faussés :

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

## Tableau avant / après

| Sélecteur | Propriété | Ancienne valeur | Nouvelle valeur | Justification |
|---|---|---|---|---|
| `*, *::before, *::after` | `box-sizing` | (absent, `content-box` par défaut) | `border-box` | Le padding et la bordure sont compris dans la largeur. `.bandeau` et `.pied` font maintenant 100 % au lieu de 100 % + 80px. |
| `.page` | `width` | `1100px` | `max-width: 1100px` | La page prend la largeur de l'écran, sans dépasser 1100px sur grand écran. |
| `.page` | `padding` | (absent) | `0 16px` | Le texte et les cartes ne touchent plus les bords de l'écran. |
| `.photo` | `width` | `900px` | `max-width: 100%` | L'image ne dépasse jamais la largeur de son parent. |
| `.photo` | `height` | `300px` | `auto` | La hauteur suit la largeur et garde le rapport 2:1 : plus de déformation. |
| `.menu` | `flex-wrap` | (absent, `nowrap` par défaut) | `wrap` | Les liens passent à la ligne quand il n'y a plus la place. |
| `.menu a` | `width` | `180px` | (supprimé) | Un lien prend la largeur de son texte, pas besoin de largeur fixe. |
| `.activites` | `flex-wrap` | (absent, `nowrap` par défaut) | `wrap` | Les cartes passent à la ligne au lieu d'être écrasées. |
| `.carte` | `width` | `340px` | `flex: 1 1 250px` | Taille idéale de 250px, la carte peut grandir pour remplir la ligne ou rétrécir sur petit écran. |

## Tests réalisés

Firefox, mode appareil, page servie par Apache dans ma VM. À chaque largeur, j'ai tapé `document.documentElement.scrollWidth` dans la console et comparé avec la largeur de l'écran.

| Largeur | `scrollWidth` | Défilement horizontal | Cartes par ligne | Menu |
|---|---|---|---|---|
| 320px | 320 | non | 1 | |
| 375px | 375 | non | 1 | |
| 768px | 768 | non | 2, puis 1 en pleine largeur | |
| 1024px | 1024 | non | 3 | |
| 1440px | 1440 | non | 3 | |

Constats :

- plus aucun défilement horizontal de 320 à 1440px ;
- le cercle témoin de l'image reste rond à toutes les largeurs : pas de déformation ;
- sur grand écran, la page reste limitée à 1100px et centrée.