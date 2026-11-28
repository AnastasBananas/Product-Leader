# anastasiaborisova.pro

Personal site of Anastasia Borisova. Static HTML on GitHub Pages, custom domain `anastasiaborisova.pro` (DNS at Squarespace Domains).

## Layout
- `index.html` — home: hero, case studies, Writing (Substack list, updated by hand), Second Brain teaser, about, skills, contact.
- `second-brain/index.html` — knowledge systems page: why context, principles, three systems with status, entity model, maturity ladder, process, Working with me.
- `assets/site.css` — shared styles (bump `?v=` in the `<link>` tags after editing).
- `assets/photo-*.webp`, `assets/og-image.jpg` — portrait and social preview; `assets/logos/` — company marks for the strip; `assets/posts/` — Substack covers (800px WebP); `assets/graph.svg` — generated relationship-map illustration for the dark band.
- `assets/Anastasia_Borisova_CV.pdf` — Download CV target. Source: Google Doc `Anastasia_Borisova_CV_Website` (copy of the CV_General master with the phone number removed). Re-export it after the master changes.
- `CNAME`, `robots.txt`, `sitemap.xml`, `404.html`.

## Preview
From `~/Claude`: the `site` entry in `.claude/launch.json` serves this folder on http://localhost:8787.

## Deploy
`git push` to `main`; GitHub Pages serves the root. Domain wiring (one time):
1. Squarespace Domains → DNS for `anastasiaborisova.pro`: four `A` records `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`; one `CNAME` `www` → `anastasbananas.github.io`. Remove the Squarespace parking records.
2. GitHub repo → Settings → Pages → Custom domain `anastasiaborisova.pro`, then tick "Enforce HTTPS" once the certificate is issued.
The old address `anastasbananas.github.io/Product-Leader/` redirects automatically after that.

## Updating Writing
Add a new `<a class="post">` card at the top of the Writing grid in `index.html`; keep six cards, drop the oldest. Titles, links and cover URLs (`<enclosure>`) come from the Substack feed: https://stacyproduct.substack.com/feed. Save the cover as `assets/posts/<slug>.webp` at 800px wide.

## Style
`assets/site.css` follows a "polaroids on a designer's working wall" system (Fuser reference): light `#fafafa` canvas with a faint grid in the hero, white cards with 16px radius and a soft shadow, 6px radius on buttons, tags and images, photos and post covers as polaroids. Fonts: Fraunces for headings 30px and up, Inter for everything else; uppercase eyebrow labels tracked at 0.14em. Colour: violet `#432dd7` for links, lines and accents (italic continuation in hero headlines), lavender `#d7defd` fill for the primary button, `#a6a5fe` outline for secondary buttons, green `#00c950` only for live status dots, amber for "building". No dark bands.
