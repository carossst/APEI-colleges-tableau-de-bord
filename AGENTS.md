# Tableau de bord APEI, collèges du Val-d'Oise : fiche de passation

État au 22 décembre 2026. `main` `c3f2f71` du 31 mars. Pas de tests. Ce jour : syntaxe de `app.js` et validité du JSON vérifiées. Mise en ligne non vérifiée.

## Lancer

```bash
python3 -m http.server 8000
```

Ouvrir par ce serveur, pas en double-cliquant : la page charge `matrice-globale.json`. Les graphiques viennent de Chart.js (CDN), il faut une connexion.

## Contenu

- `matrice-globale.json` : les données. `app.js` : l'affichage. `index.html`, `style.css`.
- Périmètre affiché : 12 collèges, 13 projets, jurys 2017, 2018 et 2021, cinq axes. Détails dans `README.md`.

## Décisions à préserver

- La page n'est pas un classement.
- Seuls les collèges documentés sur les cinq axes sont affichés.

## Pièges

- Ne pas inventer ni compléter une donnée : chaque repère vient des analyses sources.
- Le fichier `nojekyll` n'a pas le point initial (`.nojekyll`), il n'a donc pas d'effet sur GitHub Pages.

## Travailler avec un agent moins fort (local ou Codex)

- Partir de `main` à jour (`git pull`). La propriétaire et d'autres sessions modifient aussi le dépôt.
- Une seule petite tâche à la fois, sur une branche à part, avec une pull request. La propriétaire fusionne.
- Lancer les vérifications avant et après. Si un test casse, annuler le changement plutôt que modifier le test.
- Demander avant tout ce qui dépense, met en ligne, envoie un message ou touche aux données des joueurs.
- Jamais de clé, de mot de passe ou de donnée personnelle dans Git.
