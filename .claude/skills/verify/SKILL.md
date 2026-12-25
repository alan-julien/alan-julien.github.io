---
name: verify
description: Vérifier une page de alan-julien.github.io (ou le sommaire) avant et après publication. À utiliser après toute modification d'une page, avant de pousser puis une fois en ligne.
---

# Vérifier une page publiée

Méthode générale et compte rendu : skill `verifier` (`~/projets/global/skills/verifier/SKILL.md`).

## Avant de pousser
Depuis la racine du dépôt (remplacer `rhodes/` par la page modifiée) :
```bash
python3 -m http.server 4180 --bind 127.0.0.1 >/dev/null 2>&1 & S=$!; sleep 1
node ~/projets/global/skills/verifier/inspecter-page.cjs http://127.0.0.1:4180/ http://127.0.0.1:4180/rhodes/ --sortie /tmp/verif
kill $S
```
Regarder les captures (`/tmp/verif/`), puis essayer le geste modifié (filtre, saisie, bouton) avec un petit script Playwright. Nouvelle page : elle apparaît au sommaire et son lien s'ouvre.

## Après le push
Attendre une à deux minutes, puis relancer l'outil sur `https://alan-julien.github.io/<page>/` et y retrouver le changement.

## Pièges
- Les saisies vivent dans le `localStorage` : tester aussi après un rechargement.
- Le dépôt est public : relire le diff pour n'y laisser rien de privé.
