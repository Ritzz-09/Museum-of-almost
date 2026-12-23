# Architecture and design

## Product architecture
- One static `index.html` with semantic markup, inline CSS and vanilla JavaScript, plus locally supplied assets and managed photographic artwork; no package installation or external runtime dependency. The initial HTML contains the page title, meta description and Open Graph/Twitter metadata, using the committed `share-card.png` for link previews. Every seeded exhibit uses its own local or project-managed image asset rather than an unavailable external placeholder.
- Browser storage (`localStorage`) holds visitor-submitted exhibits and collected demo items. Seed gallery content is bundled in the page; three public-source-inspired concepts include citations in their expanded views and are added to a visitor's shelf once without replacing existing saves. Every exhibit card and detail ends with a plain-language core-idea statement, which visitor submissions capture separately. Changes remain local to the same browser.
- One single-page gallery with accessible detail, submission and shelf dialogs; an accessible route manifest lists `/`.
- A tiny Node static server reads `PORT`, binds `0.0.0.0`, and serves the project root for WebDev Preview.
- No backend or database: this is an interactive creative prototype, not a transactional or shared marketplace.

## Design direction
An after-hours editorial gallery staged as a sculptural miniature museum, retaining warm paper and ultramarine while treating every idea as a complete gallery exhibit.

- **Core principles:** ideas are displayed with dignity; browsing feels curious and unhurried; each work has visual presence; controls are consistent and discoverable.
- **Color philosophy:** warm paper and ink ground the museum, electric ultramarine marks discovery, and soft reflected color/shadow suggests gallery lighting; each concept retains its own artwork palette.
- **Layout paradigm:** a responsive, even grid of matching exhibit boxes keeps image frames, catalog metadata, descriptions and Read more actions consistent across the collection.
- **Signature elements:** numbered catalog labels; quiet, photoreal exhibit imagery; layered frames, sculpted plinths and subtle gallery lighting.
- **Interaction philosophy:** Read more opens each exhibit's expanded story; keyboard and touch users retain the full visual treatment and actions. Demo saves do not transfer rights.
- **Animation:** restrained frame lifts and tilts; honor `prefers-reduced-motion`; no scroll lock, external 3D runtime, or motion that blocks reading.
- **Typography:** high-contrast editorial serif for exhibition titles paired with a clean system sans for labels and controls; generous small-caps/letter-spaced catalog metadata.
- **Brand essence:** a tiny museum where unfinished ideas get a second life as collectible art; curious, tactile, generous.
- **Brand voice:** art-world poise with a playful wink. Examples: “Not finished. Not forgotten.” and “Collect the spark. Keep the question.”
- **Wordmark & logo:** outlined frame interrupted by a tiny four-point spark, paired with an editorial wordmark.
- **Signature brand color:** ultramarine `#5066F5`.
