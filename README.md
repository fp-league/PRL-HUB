The front door for PRL Esports.

Links the organisation's destinations together:

- Pinnacle Racing League (F1 26) — https://fp-league.github.io/PRL/
- PRL Esports, the organisation — https://fp-league.github.io/PRL-Esports/

Palette and typefaces are taken from the Pinnacle Racing League site
(orange on black, Russo One + Titillium Web) so the hub reads as its front
door rather than a separate product.

One static page, no build step. Edit `index.html` and push; GitHub Pages
serves it from `main` at the repository root.

To add a destination, copy an `.entry` block in the board and give it a
position number, a `--stripe` colour and a status pill (`live` or `soon`).
