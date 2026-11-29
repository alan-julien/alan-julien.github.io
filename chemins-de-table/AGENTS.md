# Chemins de table

Petite appli de plan de découpe : à partir des tables d'un café (carrées combinées par 1 à 4, rectangulaires), de la largeur et des marges des chemins et du coupon de tissu, elle calcule les pièces et les range pour consommer le moins de tissu possible. En ligne : https://alan-julien.github.io/chemins-de-table/

Lire aussi : `ETAT.md`, `CARTE.md`, `HISTORIQUE.md`, et les règles communes dans `../AGENTS.md`.

## Règles

- Tout tient dans `index.html` (sans build) ; polices Google Fonts ; charte d'Alan (couleurs des séries pour les types de tables).
- Tout en cm. Largeur coupée = largeur finie + 2 marges de largeur ; longueur coupée = table + 2 tombés + 2 marges de longueur.
- Le calcul est dans `compute()` : bandes (`solveLanes`, sens du fil respecté) puis, si autorisé, rectangles libres (`solveRects`) ; on garde le meilleur.
- Après toute modification : tester dans le navigateur du VPS (aucune erreur JavaScript, captures bureau et mobile).
