# Product requirements

## Purpose
A public-facing creative gallery of imaginative concepts, presented as collectible museum exhibits rather than an ordinary ecommerce catalog.

## Visitor experience
- Browse a curated collection of ideas with creator, category, display price where applicable, and individual artwork.
- Give every idea the same exhibit-box structure: artwork, catalog details, title, creator, summary and a clear Read more action.
- Use Read more to open an accessible expanded view with the full story and exhibit details, ending with a plain-language statement of the idea.
- Show a clear one-sentence “The idea” statement on every exhibit card and as the final line of each expanded exhibit.
- Provide a distinct realistic editorial photograph for every exhibit, kept in a consistent 4:3 card frame and served from locally bundled or managed project assets.
- Include three museum-created concepts informed by public sources; show the source link in each concept's expanded view.
- Add these three concepts to the browser-local idea shelf once without replacing any items already collected; preserve the visitor's ability to remove them.
- Search exhibits and filter by category.
- Use a clear, demo-only collect interaction. No money is charged and no legal ownership or IP rights transfer; displayed prices and collection state are illustrative.
- Visit a Remix Room that pairs two ideas and creates a surprising prompt.

## Search and sharing
- Every public page has a clear, route-appropriate document title and meta description in its initial HTML.
- Social links use matching Open Graph and Twitter Card titles/descriptions plus a museum-branded share image; route manifest titles stay aligned with page titles.

## Creator experience
- Submit an exhibit with title, creator name, category, concept/story, a separate one-sentence statement of the core idea, and an asking price.
- In this prototype, new submissions are stored only in the visitor's browser; they are not submitted to a shared server or visible to other visitors.

## Constraints and transparency
- Static, responsive single-page app; local-browser storage only; no backend, database, payment, signup, or installed framework dependencies.
- Concepts that reimagine past businesses are labeled as museum reimaginings, clearly distinguished from those businesses, and not for sale.
- Clearly communicate demo limits wherever collecting or submitting could be mistaken for a real transaction or public submission.
- Preserve keyboard access, small-screen usability and reduced-motion preferences without adding a 3D runtime dependency.
