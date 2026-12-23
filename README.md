# The Museum of Almost

**Live site:** https://museum-of-almost-gallery.embarko.app

A tiny editorial museum for imaginative, unfinished ideas with afterlives. Built as a fast, self-contained static web app with zero runtime dependencies.

![The Museum of Almost share card](share-card.png)

## Features
- **14 curated exhibits** with distinct local `WebP` miniature diorama artwork (`assets/images/`), search, category filters, and sorting.
- **91 pre-written remix editions** (`remixes.js`) covering every unique pair of the 14 seeded exhibits, rendered as dual-frame museum diptychs that can be added directly to the local gallery.
- **Exhibit detail dialog** with `←` / `→` keyboard & button navigation, deep links (`?exhibit=<id>`), copy-link share button, and save/remove shelf toggle.
- **My idea shelf** with framed `4:3` thumbnails, one-click open, remove/clear, a **Remix 2 from shelf** shortcut, and **Export / Import JSON** backup.
- **Offer an idea** submission form with optional **drag-and-drop image upload** (auto-compressed client-side and stored locally in `localStorage`).
- **Custom brand logo** (`assets/images/logo.svg`, `icon.svg`, `icon.png`) and refreshed `1200×630` social preview card (`share-card.png`).

## Run locally
With Node:
```bash
node server.mjs
```
Or with Python:
```bash
python3 -m http.server 3000
```
Then open http://localhost:3000/.
