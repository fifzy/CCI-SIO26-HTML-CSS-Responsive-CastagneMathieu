# Exercice 4 : tester une disposition

## Ce que j'ai fait

- Ajout de 3 cartes dans `index.html` (Systèmes, Sécurité, Web) : 6 cartes au total.
- Création de `exercice-4.css`, chargé après `style-responsive.css` pour remplacer la disposition Flexbox des cartes par une grille CSS Grid.
- Approche mobile first : 1 colonne par défaut, puis des media queries `min-width` pour ajouter des colonnes.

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

## Explications

- `display: grid` transforme `.activites` en grille. Les propriétés `flex` des cartes héritées de `style-responsive.css` sont ignorées : ce sont les colonnes de la grille qui décident de la taille des cartes.
- `1fr` = une part de l'espace disponible. `repeat(2, 1fr)` donne 2 colonnes égales, `repeat(3, 1fr)` 3 colonnes égales.
- `gap: 16px` règle l'espace entre les lignes et entre les colonnes, à toutes les largeurs.
- `min-width: 600px` inclut 600px : à exactement 600px, on a donc 2 colonnes, comme le demande la consigne (« de 600px à 899px »). À l'exercice 3, j'utilisais `max-width: 600px`, qui met 600px du côté étroit.
- Pas besoin de `max-width: 899px` : au-dessus de 900px, les deux media queries sont vraies, mais celle de 900px est écrite après, donc elle l'emporte.

## Tests

Firefox, mode appareil, avec la balise viewport.

| Largeur testée | Colonnes attendues | Colonnes observées | Défilement horizontal |
|---|---|---|---|
| 360px | 1 | 1 | non |
| 600px | 2 | 2 | non |
| 768px | 2 | 2 | non |
| 1280px | 3 | 3 | non |

## Problème rencontré

Lors du premier test, j'obtenais 3 colonnes à toutes les largeurs et `scrollWidth` valait 980. La balise `meta viewport` manquait dans `index.html` : le navigateur affichait la page sur une largeur virtuelle de 980px, au-dessus de 900px. Après avoir remis la balise, les résultats sont conformes.