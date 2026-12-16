## Boring Bee Co. — design system & build rules

How the site is built and styled, and the restraint rules learned from the Nov–Dec 2026 "unslop" pass (three friends independently flagged the same patterns as "feels AI-generated" before that pass). For who we are, what we sell, voice, and shipping/business facts, see `brand.md` instead — that's the "what and why," this is the "how."

### Where this lives in code
- **Design tokens:** `css/styles.css`, inside the `/* tokens:start ... tokens:end */` block. Every raw color lives there and nowhere else. Enforced by `scripts/check-tokens.sh`; run it before any push. CI runs it on push/PR too.
- **Cache-busting:** bump the `?v=` query string on `styles.css`, `hero-tier.js`, and `main.js` in `index.html` any time those files change, so GitHub Pages serves the new version instead of a cached one.

### Typography
- Sans: **Archivo** (nav, UI, body copy). Serif: **Newsreader** (headlines, product names, the wheel's center text). This pairing is deliberate and brand-specific; don't swap in default "AI template" typefaces (Inter, Poppins, Manrope, etc.), even if a request just says "something cleaner."
- Italic is a deliberate accent, not a default state for every header. It's used on the hero's second line ("*Not boring honey.*") and on the word "Free." in the rescue heading. We tried the same full-line-italic treatment on the calendar heading too; it read as generic/templatey with two of them on one page, so that one got reverted back to upright.

### Color & accent
- One accent color: leaf green (`--leaf`). Used for links, focus rings, the year-wheel's drag handle, and the solid highlight chip (`.hl-chip`) behind "Not boring" and "Free." Don't add a second "pop" accent color without a real reason; the whole point is restraint.
- Amber (spring) and molasses (fall) are the only two "mood" colors, tied specifically to the two honey flows. Don't borrow either for an unrelated feature, and don't invent a third.
- `--sold-red` is reserved for warning/sold-out states only; never decorative.

### Shape
- Pill shape (`--r-pill`, full rounding) = reserved for things you **click** (buttons, the comb toggle).
- Flat or barely-rounded rectangles = things you **read** (legend rows, static labels, badges that aren't buttons).
- Don't default every element to a pill. When everything on the page is the same rounded-pill shape, nothing specifically reads as "this is the button" anymore; that's a known generic-template tell.

### Motion — what to keep vs. cut
The single biggest lever in the unslop pass. Rule of thumb: one or two signature physics-y interactions on a page read as a brand signature; four or five stacked together read as "AI generated it and animated everything it could."

**Keep:**
- The comb-toggle slide (the stretchy "goo" pill) on the product cards. This is the one deliberate honey-physics moment; keep it unique to that control, don't echo it elsewhere.
- The year-wheel drag: grab anywhere on the dial (not just the hexagon — the hit target used to be too small for a thumb, fixed Dec 2), drag or tap a month, the color "pours" into the sections below. Subtle, functional, well-liked. Keep it, including the rubber-band stretch line and the background color-pour. `touch-action:none` lives on the `.whl` wrapper and pointer capture on the `svg`, not just the marker; don't narrow that back down.
- The hero jars' gentle float/drift and hover lift. Liked, keep. Note this is being superseded by the real 3D jars (see `3d-hero-jars.md`, PR #2, not yet merged). That upgrade is the one standing exception to "don't add more motion," because it replaces this effect rather than stacking on top of it.

**Cut (removed Dec 2, 2026; don't reintroduce without a specific reason):**
- Cursor-chasing blob fills and floating hexagon "bubble" sparkles on buttons.
- Idle pulsing/"ping" ring animations that run continuously even with no interaction.
- Oversized hover/grab scale pops (one element was growing 70%+ on hover; capped to roughly 10–25% now).

Before adding a new interaction: check whether it doubles up a physics/goo motif already used elsewhere on the page. If yes, cut it. The comb toggle already does the "honey physics" job; the buy button, the wheel's marker, and anything else don't each need their own version of it.

### Headlines — styling
- Don't add a generic uppercase "eyebrow" label floating above a heading. The site doesn't use one anywhere; don't start.
- If trimming an embellishment leaves a heading sounding bare (this happened when "Here's where we are." was briefly cut from the calendar section), that's a cue to reconsider the words in `brand.md`'s voice, not just restore the old styling by default.

### Machine-readable data
- `index.html` carries a schema.org `Product`/`Organization` JSON-LD block in `<head>` so shopping agents and crawlers can read price, availability, and SKU without scraping rendered markup. Keep it in sync with the shop section and with `brand.md`; price, sold-out state, and Stripe links especially.
- `llms.txt` at the repo root mirrors the same facts in plain language for LLM agents. Update it alongside the JSON-LD and `brand.md` whenever a product, price, or stock status changes.
- The CSP meta tag allow-lists that one inline script by its SHA-256 hash (`script-src 'self' 'sha256-...'`) rather than `'unsafe-inline'`, to keep the rest of the page's script policy strict. If the JSON-LD content changes, recompute the hash and update the CSP value, or the browser will block the block silently with no visible error unless you check the console.

### Open items / not yet done
- **Light/dark mode and a page preloader** were considered (from a later "unslop" video) and deliberately skipped: a generic light/dark toggle would fight with the honey-tied amber/molasses palette, and a preloader would be one more flourish right after a pass spent removing flourish. Revisit only if there's a concrete reason, not because a generic checklist suggests it.
- **The Cloudflare Worker checkout** (`boring-bee-checkout.boringbeeco.workers.dev`, allow-listed in CSP `connect-src`) isn't wired into any page JS yet. See `brand.md`'s shipping section for what it would do if finished, and don't assume it's live.

### When in doubt
Favor restraint. The site's motion and repeated styling patterns were the actual tell that it was AI-built; not any single element, but several generic patterns stacked on top of each other. One honey-physics moment, one accent color, real photos, specific copy. That's the brand; don't dilute it by defaulting to what's easiest to generate.
