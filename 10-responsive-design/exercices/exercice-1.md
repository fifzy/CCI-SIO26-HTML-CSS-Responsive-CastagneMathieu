# Exercice 1 : identifier les problèmes

Page testée : `index.html` avec `style.css` (état de départ), servie par Apache dans ma VM et ouverte dans Firefox sur Fedora.

## Causes du débordement

| Fichier | Élément / propriété | Valeur | Pourquoi c'est un problème sur écran étroit |
|---|---|---|---|
| index.html | `meta viewport` | absente | Le navigateur mobile affiche la page sur une largeur virtuelle de 980px puis la réduit : texte minuscule, et les media queries ne verraient jamais la vraie largeur. |
| style.css | `.page` `width` | 1100px | Largeur fixe plus grande que l'écran : le contenu principal sort à droite. |
| style.css | `.bandeau` `width` + `padding` | 100% + 40px à gauche et à droite | Le padding s'ajoute à la largeur : le bandeau fait 100% + 80px et dépasse à toutes les largeurs. |
| style.css | `.pied` `width` + `padding` | 100% + 40px à gauche et à droite | Même problème que le bandeau. |
| style.css | `.photo` `width` | 900px | Largeur fixe : l'image dépasse de tout écran de moins de 900px. |
| style.css | `.photo` `height` | 300px | L'image fait 1200 × 600 (rapport 2:1), le CSS impose 900 × 300 (rapport 3:1) : elle est écrasée en hauteur. |
| style.css | `.menu a` `width` | 180px | 4 liens + 3 espaces de 24px = 792px, trop large pour un mobile. |
| style.css | `.menu` `flex-wrap` | absent (`nowrap` par défaut) | Les liens ne passent pas à la ligne : Flexbox les écrase (environ 62px à 320px de large). |
| style.css | `.carte` `width` + `padding` + `border` | 340 + 40 + 2 = 382px | Une seule carte est plus large qu'un écran de 375px. |
| style.css | `.activites` `flex-wrap` | absent (`nowrap` par défaut) | Les 3 cartes (1186px avec les espaces) restent sur une ligne et sont rétrécies : colonnes illisibles sur mobile. |

## Méthode utilisée

| Cause | Outil | Manipulation |
|---|---|---|
| Largeur totale de la page | Console | `document.documentElement.scrollWidth` : 1100px pour un écran de 375px. |
| `.page` | Inspector + Rules | Sélection de `main.page`, lecture de `width: 1100px`, puis désactivation de la ligne : `scrollWidth` passe de 1100 à 1060. |
| `meta viewport` | Console | `document.documentElement.clientWidth` renvoie 980 au lieu de 375 en mode appareil. Vérification dans le `<head>` : la balise est absente. |
| `.bandeau` et `.pied` | Inspector + Layout (Box Model) | 1060 − 980 = 80px de trop. Le Box Model montre 980px de contenu et 40px de padding de chaque côté. |
| `.photo` | Inspector + Rules | Lecture de `width` et `height`. Le cercle témoin de l'image devient un ovale : déformation. |
| `.menu a` et `.menu` | Inspector + Rules | Lecture de `width: 180px` sur les liens, absence de `flex-wrap` sur `.menu`, calcul de la largeur totale. |
| `.carte` et `.activites` | Inspector + Rules + Layout | Lecture de `width`, `padding` et `border`, calcul de la largeur d'une carte puis des trois. |

## Largeur d'apparition du défilement horizontal

Le défilement horizontal apparaît **à toutes les largeurs**, même sur un grand écran de 1440px.

La raison : `.bandeau` et `.pied` font toujours 100% de la fenêtre plus 80px de padding. Il n'existe donc aucune largeur où ils tiennent dans l'écran.

| Largeur de la fenêtre | `scrollWidth` | Défilement |
|---|---|---|
| 320px | 1100px | oui |
| 375px | 1100px | oui |
| 768px | 1100px | oui |
| 1024px | 1104px | oui |
| 1440px | 1520px | oui |

En dessous de 1100px, `.page` ajoute son propre débordement, et en dessous de 900px, `.photo` aussi.