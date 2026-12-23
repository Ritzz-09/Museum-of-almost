<div align="center">
  <img src="assets/images/icon.png" alt="The Museum of Almost logo" width="84" height="84" />
  <h1>The Museum of Almost</h1>
  <p><em>Not finished. Not forgotten. A tiny editorial museum for ideas with afterlives.</em></p>

  <p>
    <a href="https://museum-of-almost-gallery.embarko.app"><img src="https://img.shields.io/badge/Live%20Site-museum--of--almost--gallery-5066F5?style=flat-square" alt="Live Site" /></a>
    <img src="https://img.shields.io/badge/Exhibits-14-191a19?style=flat-square" alt="14 Exhibits" />
    <img src="https://img.shields.io/badge/Remix%20Editions-91-e88a68?style=flat-square" alt="91 Remix Editions" />
    <img src="https://img.shields.io/badge/Dependencies-Zero-2f6b4f?style=flat-square" alt="Zero Dependencies" />
  </p>

  <p>
    <a href="https://museum-of-almost-gallery.embarko.app"><strong>Visit the Live Museum ↗</strong></a>
    &nbsp;·&nbsp;
    <a href="#features">Features</a>
    &nbsp;·&nbsp;
    <a href="#exhibit-collection">Collection</a>
    &nbsp;·&nbsp;
    <a href="#run-locally">Run Locally</a>
  </p>
</div>

<br />

<p align="center">
  <a href="https://museum-of-almost-gallery.embarko.app">
    <img src="share-card.png" alt="The Museum of Almost preview card" width="100%" />
  </a>
</p>

---

## About

**The Museum of Almost** is a self-contained static gallery that treats unfinished concepts, civic experiments, and speculative ideas as collectible museum exhibits. Every work pairs a handcrafted 3D miniature diorama photograph with a story, catalog metadata, and a plain-language one-sentence *“The idea”* statement.

No backend, no database, no build step, and no runtime dependencies — everything runs in a single browser session using `localStorage`.

---

## Features

| Feature | Details |
| :--- | :--- |
| **14 Curated Exhibits** | Each has its own local `WebP` miniature diorama (`assets/images/`), category tag, catalog number, story, and plain-language core idea. |
| **91 Pre-Written Remixes** | [`remixes.js`](remixes.js) holds every unique pair (`14 × 13 ÷ 2 = 91`) with custom titles, stories, motifs, and dual-frame **museum diptych** artwork. Add any remix directly into the main gallery. |
| **Detail Modal & Deep Links** | Browse smoothly with `←` / `→` buttons or arrow keys, share direct `?exhibit=<id>` URLs with a one-click copy button, and toggle shelf saves in place. |
| **My Idea Shelf** | Framed `4:3` thumbnails, one-click open, remove/clear controls, a **Remix 2 from shelf** shortcut, and **Export / Import JSON** backup. |
| **Offer an Idea** | Visitors can add their own exhibits locally with optional **drag-and-drop image upload** (auto-compressed client-side to WebP/JPEG so it fits cleanly in `localStorage`). |
| **Search, Filter & Sort** | Instant filtering across four gallery wings (*Tiny worlds*, *Soft systems*, *Odd utilities*, *Future myths*), full-text search, and sorting. |
| **Accessible & Responsive** | Semantic `<dialog>` modals, keyboard navigation, reduced-motion support, and mobile-friendly layouts. |

---

## Exhibit Collection

| # | Exhibit | Category | Link |
| :-: | :--- | :--- | :--- |
| 01 | **A Library That Lends You Your Future Memories** | Tiny worlds | [Open ↗](https://museum-of-almost-gallery.embarko.app/?exhibit=seed-01) |
| 02 | **Weather for Unsent Letters** | Soft systems | [Open ↗](https://museum-of-almost-gallery.embarko.app/?exhibit=seed-02) |
| 03 | **A Garden That Grows When Someone Listens** | Soft systems | [Open ↗](https://museum-of-almost-gallery.embarko.app/?exhibit=seed-03) |
| 04 | **The Lost-and-Found for Shadows** | Odd utilities | [Open ↗](https://museum-of-almost-gallery.embarko.app/?exhibit=seed-04) |
| 05 | **The Last Shop on the Way to Sleep** | Tiny worlds | [Open ↗](https://museum-of-almost-gallery.embarko.app/?exhibit=seed-05) |
| 06 | **A Map of Places Where Time Goes Quiet** | Soft systems | [Open ↗](https://museum-of-almost-gallery.embarko.app/?exhibit=seed-06) |
| 07 | **Moon for Someone Who Missed It** | Future myths | [Open ↗](https://museum-of-almost-gallery.embarko.app/?exhibit=seed-07) |
| 08 | **A Pocket Forecast for Brave Beginnings** | Future myths | [Open ↗](https://museum-of-almost-gallery.embarko.app/?exhibit=seed-08) |
| 09 | **A Listening Room with Permission** *(reimagining)* | Soft systems | [Open ↗](https://museum-of-almost-gallery.embarko.app/?exhibit=reimagined-listening-room) |
| 10 | **A Robot That Follows the Sun** *(reimagining)* | Odd utilities | [Open ↗](https://museum-of-almost-gallery.embarko.app/?exhibit=reimagined-sun-tracking-robot) |
| 11 | **A Neighborhood Cleaning Co-op** *(reimagining)* | Soft systems | [Open ↗](https://museum-of-almost-gallery.embarko.app/?exhibit=reimagined-neighborhood-coop) |
| 12 | **The Neighborhood Mending Table** *(public source)* | Soft systems | [Open ↗](https://museum-of-almost-gallery.embarko.app/?exhibit=internet-mending-table) |
| 13 | **The Cooler-Route Club** *(public source)* | Odd utilities | [Open ↗](https://museum-of-almost-gallery.embarko.app/?exhibit=internet-cooler-route) |
| 14 | **The Garden That Drinks Twice** *(public source)* | Soft systems | [Open ↗](https://museum-of-almost-gallery.embarko.app/?exhibit=internet-graywater-garden) |

Source citations for exhibits 12–14 are linked inside each exhibit's expanded view and documented in [`research-notes.md`](research-notes.md).

---

## Project Structure

```text
.
├── index.html              # Single-page app (markup, inline CSS, vanilla JS)
├── remixes.js              # All 91 pre-written remix catalog entries
├── server.mjs              # Lightweight Node static server (with .webp MIME type)
├── share-card.png          # 1200×630 Open Graph / Twitter preview card
├── manus-routes.json       # Route manifest
├── embarko.json            # Embarko app ID for redeploys
├── assets/
│   └── images/
│       ├── hero-gallery.webp       # Full-res hero diorama (2496×1664)
│       ├── *.webp                  # 14 exhibit dioramas (1200×800)
│       ├── logo.svg                # Open-frame + ultramarine spark logo mark
│       ├── icon.svg                # Vector favicon / app icon
│       └── icon.png                # 256×256 PNG app icon
├── architecture.md         # Design direction & brand notes
├── requirements.md         # Product requirements & transparency constraints
└── research-notes.md       # Public source citations for exhibits 12–14
```

---

## Run Locally

No install step needed. Start with **Node**:

```bash
node server.mjs
```

Or with **Python**:

```bash
python3 -m http.server 3000
```

Then open **http://localhost:3000/**.

---

## Deployment Notes

This project is deployed as a static site at **[museum-of-almost-gallery.embarko.app](https://museum-of-almost-gallery.embarko.app)**.

- Because there is no build step, deploy the repository root directly (keep `index.html`, `remixes.js`, and `assets/` at the top level).
- Avoid adding a separate `public/` directory unless your static host is explicitly configured for it, as some hosts auto-serve `public/` instead of the root.

---

## Transparency

The Museum of Almost is a **creative prototype**, not a real marketplace. Displayed prices are illustrative, collecting saves locally to your browser only, no payments occur, and no intellectual-property rights are transferred. Museum reimaginings are clearly labeled and not for sale.
