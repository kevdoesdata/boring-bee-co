## Boring Bee Co. — brand

Who we are, what we actually offer, and how we sound. Read this before writing any copy, answering a question about the business, or touching product/shipping facts anywhere on boringbeeco.com. For typography, color, motion, and other implementation rules, see `design-system.md` instead — this file is the "what and why," that one's the "how."

### Who we are
- A small, family-run apiary in Deerfield Beach, FL. Not a co-op, not a relabeled wholesale operation. Run by a family of four — Brazilian parents and their American-born sons, all Florida locals. Every jar comes from hives we keep ourselves.
- Two flows a year (spring, fall), sold as 1 lb jars, liquid or with comb — comb doesn't cost extra.

### The name is the pitch
"Boring Bee Co." → "Not boring honey." The joke *is* the brand voice: deliberately unglamorous, un-hyped, a little dry. A business that undersells itself on purpose because the product doesn't need the hype. No founder mythology, no "crafted with passion" copy.

### Values, specific enough to check against
- **Honest over hyped.** Say what's literally true (raw, unheated, unfiltered, the actual price) instead of reaching for words that make a plain fact sound more impressive ("artisanal," "handcrafted," "premium," "elevated"). If a sentence needs a buzzword to sound good, that's a sign to cut it, not dress it further.
- **Small is the point, not an apology.** No growth-brand or "scaling" energy. Two flows a year from our own hives is the whole offer. Don't pad copy to sound bigger than that.
- **The bee rescue is a real value, not a funnel.** We move swarms and hives for free, whether or not it ever turns into a sale. Keep that framed as what it is. Don't dress it in urgency language or calls-to-action beyond "email us."
- **Real photos only.** Actual product photos, or (once merged) the accuracy-checked 3D jar renders — see `3d-hero-jars.md`. No stock photography, no placeholder-style AI-generated jar art. Same honesty value as the copy rule above, applied to images.

### Voice check for any new copy
Would this sentence embarrass someone who actually keeps bees? Does it make an ordinary fact sound more impressive than it is? If yes to either, cut it.

### Products, at a glance
- Spring flow — light & citrusy (orange blossom, saw palmetto, wild mango). Currently **sold out**; site points people to Facebook for next spring's waitlist.
- Fall flow — dark & malty (Brazilian pepper, sea grape, melaleuca). In stock.
- Both: 1 lb jar, $25, liquid or with comb.
- Checkout is four static Stripe Payment Links (spring/fall × liquid/comb), not an on-site cart — the buy button goes straight to Stripe's own hosted checkout page. Quantity 1–99 per link.

### Shipping & fulfillment
**Live today (confirmed against the actual Stripe setup, Dec 2026):**
- Every Payment Link offers the buyer two options at Stripe's own checkout: **free shipping anywhere in the US** (roughly 3–7 business days) or **free pickup in Deerfield Beach, FL**. Both are $0 — there's no paid-shipping tier live right now, and no shipping cost to factor into pricing.
- US only. Stripe collects name, email, and billing/shipping address at checkout.
- No live cart/bag on the site itself and no live address-based shipping calculator. The CSP in `index.html` allow-lists a Cloudflare Worker domain (`boring-bee-checkout.boringbeeco.workers.dev`) in `connect-src`, but nothing in the site's JS actually calls it yet — that's prepared, unused capacity, not an active feature.

**Explored but not merged — don't treat as current:**
- A branch from Nov 24, 2026 (`shipping-checkout`) sketched a real on-site bag with a Cloudflare Worker doing tiered flat-rate shipping: $12 Southeast, $17 East/Midwest/South-central, $23 West (incl. Alaska & Hawaii), free at $75+ subtotal, pickup still $0, orders over 24 jars routed to email instead of checkout. That code exists on the branch but was never merged to `main`. If it ships later, update this section (and the JSON-LD/`llms.txt`) together; until then, the two-free-options version above is the truth.

**Open / not yet confirmed — check before asserting either way:**
- Whether Florida's cottage food law actually permits shipping this honey out of state (the law covers honey and doesn't require a food permit under a $250k/year sales cap; wholesale/consignment is a separate rule that doesn't apply here, but out-of-state shipping specifically hasn't been confirmed against it).
- Label wording: net weight must be printed on the jar label (it was blank on an earlier draft; don't ship a jar with that field empty), and **"100% organic" can't appear anywhere** (site copy, labels, or otherwise) unless the honey is certified organic, which it is not known to be. Treat that phrase as banned until proven otherwise.

### Contact
boringbeecompany@gmail.com for anything outside the normal buy flow — bulk/wholesale questions, pickup scheduling, rescue timing exceptions. Facebook: facebook.com/boringbeecompany.

### Keeping facts in sync
`index.html` carries schema.org JSON-LD and the repo has a root `llms.txt`; both restate the facts in this file (price, flow, stock status, shipping) for AI agents and crawlers. When a fact here changes, update those two as well. See `design-system.md` for exactly where that code lives.
