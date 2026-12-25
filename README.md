<div align="center">
  <img src="assets/images/icon.png" alt="The Museum of Almost logo" width="84" height="84" />
  <h1>The Museum of Almost</h1>
  <p><em>Not finished. Not forgotten. A tiny editorial museum for ideas with afterlives.</em></p>

  <p>
    <a href="https://museum-of-almost-gallery.embarko.app"><img src="https://img.shields.io/badge/Live%20Site-museum--of--almost--gallery-5066F5?style=flat-square" alt="Live Site" /></a>
    <img src="https://img.shields.io/badge/Exhibits-20-191a19?style=flat-square" alt="20 Exhibits" />
    <img src="https://img.shields.io/badge/Remix%20Pairs-190-e88a68?style=flat-square" alt="190 Remix Pairs" />
    <img src="https://img.shields.io/badge/Dependencies-Zero-2f6b4f?style=flat-square" alt="Zero Dependencies" />
  </p>

  <p>
    <a href="https://museum-of-almost-gallery.embarko.app"><strong>Visit the Live Museum ↗</strong></a>
    &nbsp;·&nbsp;
    <a href="#demo-video">Demo Video</a>
    &nbsp;·&nbsp;
    <a href="#the-idea-behind-it">The Idea</a>
    &nbsp;·&nbsp;
    <a href="#what-you-can-do">What It Does</a>
    &nbsp;·&nbsp;
    <a href="#gallery-preview">Gallery Preview</a>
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

## Demo Video

<p align="center">
  <a href="docs/demo/embarko-demo.mp4">
    <img src="docs/screenshots/hero.png" alt="Watch The Museum of Almost demo video" width="100%" />
  </a>
  <br />
  <a href="docs/demo/embarko-demo.mp4"><strong>▶ Watch the full walkthrough (docs/demo/embarko-demo.mp4) ↗</strong></a>
</p>

<sub>Full screen recording of the 3D curtains opening, open-sky WebGL 3D Atrium, 20 miniature dioramas across Light & Dark modes, 3D Room, and Remix Lab.</sub>

---

## The Idea Behind It

Most great ideas never become finished companies, apps, or products — they get scribbled in a notebook, paused halfway, or outlived by the moment that sparked them. Usually, the internet treats them like dead ends.

**The Museum of Almost** asks a gentler question: *what if unfinished ideas got a quiet room, good lighting, and a second life as art?*

Instead of a loud marketplace or a feed chasing trends, the site is staged like an **after-hours miniature museum**:
- Warm paper walls, crisp editorial serif typography, and signature **ultramarine (`#5066F5`)** accents.
- Every concept is photographed as a **handcrafted 3D miniature diorama** sitting on a travertine plinth — giving small thoughts the dignity of a real exhibition piece.
- Every exhibit ends with a single, plain-language **“The idea”** sentence so the heart of a concept is never buried in jargon.

---

## What You Can Do

1. **Explore the Gallery**
   Browse **14 curated exhibits** across four wings (*Tiny worlds*, *Soft systems*, *Odd utilities*, and *Future myths*). Search instantly, filter by wing, and sort by featured, price, or newest.

2. **Open & Read Full Stories**
   Click any card (or press `Read more ↗`) to open an accessible detail modal with the full story, source citations where applicable, **← / → keyboard & button navigation**, and a **one-click link copy button** that shares a direct `?exhibit=<id>` URL.

3. **Collect on Your Idea Shelf**
   Save favorite sparks (or remove them directly inside the modal) to **My idea shelf** — a personal browser-local shelf with framed `4:3` thumbnails, one-click jump-to-exhibit, a **Clear shelf** link, and **Export / Import JSON** backup so you never lose your collection.

4. **Remix Two Ideas Into Something New**
   Pick any two exhibits in the **Remix Room** (or launch straight from your shelf with **Remix 2 from shelf →**). Every unique pair of the 14 seeded exhibits has a **pre-written museum remix edition** (`91` combinations in [`remixes.js`](remixes.js)) with a custom title, story, prompt, and dual-frame **diptych artwork**. Click **Add to gallery +** to hang it right on the main wall.

5. **Offer an Almost of Your Own**
   Use **Offer an idea** to publish a new exhibit directly into your local browser gallery. Write a title, story, and one-sentence core idea, and optionally **drag-and-drop your own image** (auto-compressed client-side to WebP/JPEG to fit cleanly in `localStorage`).

---

## Features

| Feature | What It Includes |
| :--- | :--- |
| **14 Curated Exhibits** | Each exhibit features its own optimized local `WebP` miniature diorama (`1200×800`), catalog number, story, creator credit, and plain-language *“The idea”* statement. |
| **91 Remix Editions** | Pre-written catalog in [`remixes.js`](remixes.js) for every unique pair (`14 × 13 ÷ 2 = 91`), rendered as dual-frame **museum diptychs** that can be added straight to the main gallery. |
| **Detail Modal & Navigation** | Accessible `<dialog>` with crisp inline SVG controls, `←` / `→` button & keyboard navigation, one-click link copy, and shareable `?exhibit=<id>` deep links. |
| **My Idea Shelf** | Personal browser-local shelf with framed `4:3` thumbnails, quick open/remove, **Clear shelf**, a **Remix 2 from shelf** shortcut, and **Export / Import JSON** backup. |
| **Offer an Idea** | Local exhibit submission form with optional **drag-and-drop image upload** (auto-compressed client-side to WebP/JPEG to fit cleanly in `localStorage`). |
| **Search, Filter & Sort** | Instant filtering across 4 wings (*Tiny worlds*, *Soft systems*, *Odd utilities*, *Future myths*), full-text search, and sorting by featured, price, or newest. |
| **Custom Brand & Preview** | Open-frame + ultramarine spark vector logo (`logo.svg`, `icon.svg`, `icon.png`) and a `1200×630` social share card (`share-card.png`) with full `og:image` / `twitter:image` URLs. |
| **Zero Dependencies** | Pure HTML, inline CSS, and vanilla JS — no build step, no backend, no tracking, mobile-friendly, and honors `prefers-reduced-motion`. |

---

## Screenshots

### Hero Showcase (Daylight & After-Hours Dark Mode)
<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/hero.png" alt="Bold layered ALMOST. hero showcase" width="100%" /><br />
      <sub><strong>3D Daylight Hero</strong> · interactive parallax & floating corner pills</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/3d-after-hours.png" alt="After-hours dark gallery mode" width="100%" /><br />
      <sub><strong>After-Hours Dark Mode</strong> · toggleable midnight gallery lighting</sub>
    </td>
  </tr>
</table>

### 3D Coverflow Spotlight
![Interactive 3D coverflow spotlight](docs/screenshots/3d-coverflow.png)

### Gallery Grid & Filters
![The Museum of Almost gallery grid](docs/screenshots/gallery.png)

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/exhibit-detail.png" alt="Exhibit detail modal" width="100%" /><br />
      <sub><strong>Exhibit Detail Modal</strong> · link share, ← / → navigation & full story</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/remix-room.png" alt="The Remix Room with live diptych preview" width="100%" /><br />
      <sub><strong>The Remix Room</strong> · live dual-frame diptych edition & prompt</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/idea-shelf.png" alt="My idea shelf modal" width="100%" /><br />
      <sub><strong>My Idea Shelf</strong> · framed thumbnails, Remix shortcut & JSON backup</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/offer-an-idea.png" alt="Offer an idea submission form" width="100%" /><br />
      <sub><strong>Offer an Idea</strong> · submit locally with optional drag-and-drop visual upload</sub>
    </td>
  </tr>
</table>

---

## Gallery Preview

A look at the miniature diorama collection inside the museum — click any image to open that exhibit live:

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://museum-of-almost-gallery.embarko.app/?exhibit=seed-01"><img src="assets/images/future-memories.webp" alt="A Library That Lends You Your Future Memories" width="100%" /></a><br />
      <sub><strong>01 · Future Memories</strong></sub>
    </td>
    <td align="center" width="33%">
      <a href="https://museum-of-almost-gallery.embarko.app/?exhibit=seed-02"><img src="assets/images/weather-unsent-letters.webp" alt="Weather for Unsent Letters" width="100%" /></a><br />
      <sub><strong>02 · Weather for Unsent Letters</strong></sub>
    </td>
    <td align="center" width="33%">
      <a href="https://museum-of-almost-gallery.embarko.app/?exhibit=seed-03"><img src="assets/images/listening-garden.webp" alt="A Garden That Grows When Someone Listens" width="100%" /></a><br />
      <sub><strong>03 · Listening Garden</strong></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="https://museum-of-almost-gallery.embarko.app/?exhibit=seed-04"><img src="assets/images/lost-and-found-shadows.webp" alt="The Lost-and-Found for Shadows" width="100%" /></a><br />
      <sub><strong>04 · Lost-and-Found for Shadows</strong></sub>
    </td>
    <td align="center" width="33%">
      <a href="https://museum-of-almost-gallery.embarko.app/?exhibit=seed-05"><img src="assets/images/last-shop-sleep.webp" alt="The Last Shop on the Way to Sleep" width="100%" /></a><br />
      <sub><strong>05 · Last Shop on the Way to Sleep</strong></sub>
    </td>
    <td align="center" width="33%">
      <a href="https://museum-of-almost-gallery.embarko.app/?exhibit=seed-06"><img src="assets/images/quiet-places-map.webp" alt="A Map of Places Where Time Goes Quiet" width="100%" /></a><br />
      <sub><strong>06 · Map of Quiet Places</strong></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="https://museum-of-almost-gallery.embarko.app/?exhibit=seed-07"><img src="assets/images/moon-encore.webp" alt="Moon for Someone Who Missed It" width="100%" /></a><br />
      <sub><strong>07 · Moon for Someone Who Missed It</strong></sub>
    </td>
    <td align="center" width="33%">
      <a href="https://museum-of-almost-gallery.embarko.app/?exhibit=seed-08"><img src="assets/images/pocket-forecast.webp" alt="A Pocket Forecast for Brave Beginnings" width="100%" /></a><br />
      <sub><strong>08 · Brave Beginnings Forecast</strong></sub>
    </td>
    <td align="center" width="33%">
      <a href="https://museum-of-almost-gallery.embarko.app/?exhibit=reimagined-listening-room"><img src="assets/images/listening-room.webp" alt="A Listening Room with Permission" width="100%" /></a><br />
      <sub><strong>09 · Listening Room</strong></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="https://museum-of-almost-gallery.embarko.app/?exhibit=reimagined-sun-tracking-robot"><img src="assets/images/sun-tracking-robot.webp" alt="A Robot That Follows the Sun" width="100%" /></a><br />
      <sub><strong>10 · Sun-Following Robot</strong></sub>
    </td>
    <td align="center" width="33%">
      <a href="https://museum-of-almost-gallery.embarko.app/?exhibit=reimagined-neighborhood-coop"><img src="assets/images/neighborhood-coop.webp" alt="A Neighborhood Cleaning Co-op" width="100%" /></a><br />
      <sub><strong>11 · Cleaning Co-op</strong></sub>
    </td>
    <td align="center" width="33%">
      <a href="https://museum-of-almost-gallery.embarko.app/?exhibit=internet-mending-table"><img src="assets/images/mending-table.webp" alt="The Neighborhood Mending Table" width="100%" /></a><br />
      <sub><strong>12 · Mending Table</strong></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="https://museum-of-almost-gallery.embarko.app/?exhibit=internet-cooler-route"><img src="assets/images/cooler-route.webp" alt="The Cooler-Route Club" width="100%" /></a><br />
      <sub><strong>13 · The Cooler-Route Club</strong></sub>
    </td>
    <td align="center" width="33%">
      <a href="https://museum-of-almost-gallery.embarko.app/?exhibit=internet-graywater-garden"><img src="assets/images/graywater-garden.webp" alt="The Garden That Drinks Twice" width="100%" /></a><br />
      <sub><strong>14 · The Garden That Drinks Twice</strong></sub>
    </td>
    <td align="center" width="33%">
      <a href="https://museum-of-almost-gallery.embarko.app/"><img src="assets/images/hero-gallery.webp" alt="Museum of Almost Hero Diorama" width="100%" /></a><br />
      <sub><strong>Hero · The Gallery Portal</strong></sub>
    </td>
  </tr>
</table>

<p align="center">
  <sub>Source citations for exhibits 12–14 are linked inside each exhibit's expanded view and documented in <a href="research-notes.md"><code>research-notes.md</code></a>.</sub>
</p>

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
