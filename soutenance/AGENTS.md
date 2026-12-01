# Soutenance — suivi des invités

Tableau flexible pour suivre les invités de la soutenance de thèse d'Alan (message envoyé, buffet, présence, lien, apport au buffet…). Publiée sur https://alan-julien.github.io/soutenance/

Lire aussi : `ETAT.md`, `CARTE.md`, `HISTORIQUE.md`, et les règles communes dans `../AGENTS.md`.

## Règles

- Tout tient dans `index.html` (sans build), charte d'Alan.
- Les données restent dans le navigateur (localStorage, clé `soutenance-invites-v1`) : jamais de nom d'invité dans le dépôt (il est public).
- Ne pas changer la clé localStorage ni le format sans migration : Alan perdrait son tableau.
