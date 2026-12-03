# Soutenance — chrono des slides

Chrono pour la soutenance de thèse d'Alan : il saisit chaque slide et sa durée, puis la page affiche en grand le temps écoulé et la slide où il devrait être, en gardant l'écran allumé. Publiée sur https://alan-julien.github.io/soutenance-chrono/

Lire aussi : `ETAT.md`, `CARTE.md`, `HISTORIQUE.md`, et les règles communes dans `../AGENTS.md`.

## Règles

- Tout tient dans `index.html` (sans build), charte d'Alan (écran de soutenance sur fond indigo).
- Données dans le navigateur (localStorage, clé `soutenance-chrono-v1`) ; ne pas changer la clé ni le format sans migration.
- Le chrono repose sur des horodatages (`startedAt`, `pausedAcc`, `pausedAt`) : il survit à un rechargement ou à une mise en veille.
