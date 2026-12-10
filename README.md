# Saad Fakry — Portfolio

Live site: https://aboleila-engineer.github.io/

This repository powers my personal portfolio website through GitHub Pages. The whole site is one static `index.html`: no build step, no framework, no JavaScript libraries.

## How to edit the site

You do not need any tools installed. Everything can be edited in the browser:

1. Open `index.html` in this repository.
2. Click the pencil icon (Edit this file).
3. Make your changes, then press **Commit changes**.
4. The live site updates by itself within a minute or two.

## How the page is built

The layout is a 12-column grid. Every block is a card inside `<div class="bento">`, and its width comes from its class:

- `card hero` — the headline block, 7 columns.
- `card now` — the blue "Currently" block, 5 columns.
- `card stat` — one of the four number blocks, 3 columns each. `stat amber` is the highlighted one.
- `card proj` — a project card, 5 columns. `card proj big` is 7 columns and `card proj third` is 4 columns, so the cards in each row add up to 12.
- `card stack` — the dark "Stack" band, full width, items laid out in four columns.
- `card certs` — the certificates list, full width, three columns.
- `card contact` — the dark closing block.

Colors live at the top of the file under `:root`:

- `--bg` page background, `--card` card background, `--ink` main text, `--muted` secondary text.
- `--line` borders, `--amber` highlight and accent, `--blue` the "Currently" block, `--dark` the two dark blocks.

The page adapts on its own: cards go to half width below 1080px, and below 760px everything stacks in one column.

## Common edits

- **Change text (name, contact):** edit the text between the HTML tags. The nav, the hero card and the contact card hold most of it.
- **Add a project:** copy one whole `<div class="card proj"> ... </div>` block, paste it below the others, and change the number label (`01 / Project`), the title, the description, the tags, the GitHub link and the kind label (`REST`, `UI`, `DATA`, `ML`). Keep the widths in each row adding up to 12.
- **Remove a project:** delete its whole `<div class="card proj ..."> ... </div>` block and renumber the labels.
- **Add a certificate:** put the image in the `certs/` folder, then copy one `<button class="c" ...>` row inside `card certs` and change its `data-` attributes: `data-img` (path to the image), `data-title`, `data-issuer`, `data-date`, `data-skills` (separated by `|`), `data-note`, and `data-verify` (the verification link, when there is one). Then update the visible title, issuer and year inside the row, and the `13 total` counter. Clicking the row opens the image in a modal that reads those attributes, so nothing else needs editing.
- **Change colors:** edit the values under `:root`.

## Files

- `index.html` — the whole website: structure, styles and the small script that opens certificates.
- `certs/` — one image per certificate, opened by the certificate rows.
- `4-og-v2.png` — the preview image shown when the site is shared.
- `README.md` — this guide.
