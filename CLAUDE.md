# CLAUDE.md: Cavalli Estates

Read automatically by Claude Code in this repo. Built and maintained by El Valle Marketing (Daniel Williams-Lopez).

## The client

Cavalli Estates: a 137-acre private estate in Edna Valley, San Luis Obispo, California. Weddings and events, three rental residences (Ranchhouse, Villa, Vineyard House), a working lavender farm, a tasting room, equestrian, and an animal sanctuary. Open questions for the client live in `QUESTIONS.md`.

## How changes ship (house rules)

`main` is the live site. Netlify publishes every push to `main` within about a minute, so nothing goes to `main` directly.

1. **Branch first.** Never commit or push to `main`.
   - Client-facing work (copy, design, photos, new pages): use the preview branch `cavalli`. It falls behind `main`, so bring it up to date first: `git fetch origin && git checkout cavalli && git merge origin/main`. Then commit and push. The client sees it at https://cavalli.preview.elvallemarketing.com about a minute later.
   - Internal fixes (typo, broken link, small tweak): a short-lived branch off `main` is fine.
2. **Review before main.** Run `/code-review` on the change and fix what it finds before opening or merging a pull request into `main`.
3. **Client sign-off, then merge.** Open a pull request into `main` and merge it only after Daniel confirms the client approved (or, for internal fixes, after Daniel approves). Merging publishes the live site.
4. No Netlify Drop or manual deploys. They skip review and the next push overwrites them.

## Content and design rules

- **Never invent facts.** No made-up prices, capacities, dates, specs, stats, testimonials or partner claims. Missing values render with the `.todo` style ("By enquiry", "to be confirmed") and get added to `QUESTIONS.md`.
- **Contact details:** public email is `cavalli.estates@gmail.com`, booking phone 805-242-1154. Keep personal addresses and the county code-enforcement line off every public page.
- **Brand tokens are locked.** Use the values below exactly. Never approximate a color or swap a font silently. If you need a token that is not listed, stop and ask.
- **Real photos only** (`assets/`). No stock or AI-generated people, places, animals or products. Where a photo is missing, leave a labeled placeholder with a short shot list.
- **No em-dashes** in copy or code comments.
- **Copy:** plain verbs, no filler. Quiet luxury in the design, not in adjectives.
- **Quality floor:** works at 360px wide, visible keyboard focus, WCAG AA contrast, respects `prefers-reduced-motion`, Lighthouse performance 95+ on mobile, web-sized images.
- **Forms** use Netlify Forms. Keep `data-netlify="true"`, the form `name`, and the honeypot field.

## Brand tokens (`css/style.css`)

Proposed direction, not yet confirmed by the client (see `QUESTIONS.md`). Treat as locked until they say otherwise.

- Ivory `#FAF7F0` (background), `#F3EEE3`, `#EAE3D4`
- Warm charcoal `#24211C` (text and dark grounds), deepest `#1B1815`
- Body ink `#55503F`, captions `#6E6753`
- Bronze-gold accent `#9C7C46`, deep `#7E6338`, soft `#C6A874`
- Lavender `#7A6C93`, soft `#C9BFD8`; sage `#7C8663`
- Type: Cormorant Garamond (display serif), Jost (sans). Square corners (`--radius: 0`).
- Logo: text wordmark (`assets/img/brand/`).

## How the site is built

Plain static HTML, CSS and vanilla JS. No framework, no build step for the main site. Netlify publishes the repo root, so any new non-web file needs a 404 redirect in `netlify.toml` (README, QUESTIONS, CLAUDE.md, `shop-data/` and `tools/` are already hidden).

- Pages: one `.html` per page in the root. Shared styles in `css/style.css`, scripts in `js/main.js`.
- `netlify/functions/`: `availability.mjs` (booking calendar) and `slocds-events.mjs`.
- **Shop:** product data lives in `shop-data/catalog.py`. Do not hand-edit the product grid in `shop.html`; edit the catalog and run `python3 shop-data/build_shop.py`. Shopify checkout setup is in `shop-data/README.md`.
- **v2 preview** (the "quiet luxury" revamp): `v2/` is generated. Edit the root pages, then run `python3 tools/build_v2.py`. Never edit `v2/*.html` by hand. The v2 home page comes from `concept.html`.
- Security headers and a Content Security Policy are in `netlify.toml`. A new third-party script, font or embed needs its domain added there, or it will be blocked.
