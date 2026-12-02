# Ducks ’n Puddles: Shopify design

A clickable design prototype for the Shopify side of Ducks ’n Puddles. ducksnpuddles.com stays custom-built. This folder covers the two Shopify templates in the brief:

| File | Shopify template | Purpose |
|---|---|---|
| `index.html` | `templates/index.json` | Shop homepage, built for browsing and finding products |
| `reserve.html` | `templates/product.reserve.json` | Pre-launch $1 reservation page: email capture plus deposit |

Checkout is **not** designed in this phase. Pressing "Reserve for $1" checks the email field, then shows a toast where Shopify checkout would open.

## Viewing it

Run the main site's dev server and open the prototype on it:

```bash
npm run dev
```

Then go to http://localhost:3000/shopify-design (the reservation page is `/shopify-design/reserve.html`). `app/shopify-design/[[...path]]/route.ts` serves this folder in development only. A production build answers 404, so the mock store never ships with ducksnpuddles.com.

**Standalone files:** `standalone/index.html` and `standalone/reserve.html` are single files with every font, style, script and image inlined, so they open by double-click with no internet or asset folder. Keep the two side by side, since they link to each other. Rebuild after any change with `node shopify-design/tools/build-standalone.mjs`.

The folder also works on its own with any static server, e.g. `python3 -m http.server 4310 --directory shopify-design`.

`reserve.html?duck=chi-chi` opens the page with a duck already chosen (`vincey`, `chi-chi`, `goosey`, `trio`, `undecided`). Every "Reserve" button on the homepage uses this link.

**Open items:** hidden by default. Add `?review` to a URL (e.g. `index.html?review`) to show the orange button at the bottom left, which outlines every piece of copy, price or campaign detail that is still waiting on the client, and lists them.

## Brand

The tokens come straight from the main site's `styles/tokens.css`: the same palette, the same ink (`#10264A`), and the same three typefaces (Bangbang for display, Poppins for text, DM Mono for labels, plus Edu QLD Beginner for character lines). It also keeps the 1.5px ink outlines on flat colour, the cloud eyebrow sticker, and the button with its arrow badge. The changes for Shopify are:

- The cloud sticker is pure CSS here, so it can live in a Liquid snippet without React.
- Section grounds follow a fixed order (pale blue, then cream, then a dark panel) so that sections from the theme editor can be reordered and still look right.
- Product cards follow Shopify's card pattern (media, title, price, button), with the main site's "duck peeking out from behind its bottle" moved into the hover state.

## Homepage sections → Shopify

**Reworked to the client's pre-launch landing page feedback (Dec 2026).** The page has one job — reserving a duck for $1 — so it is simpler and the products, characters and photos carry it. The header is short (Meet the Ducks · Meet the Puddle · How It Works · Our Story · **Reserve Your Duck**), with no Blog, Store, cart or duck dropdown, and phones get a sticky Reserve bar once the hero's button scrolls away. The footer is minimal: tagline, socials, email and one row of links.

| Order | Section | Shopify implementation |
|---|---|---|
| 1 | Hero — the client's wording, the three production bottles with the character art | custom `hero-split` |
| 2 | How It Works — "Big Adventures Start with $1." three steps | custom `steps` (three blocks) |
| 3 | The Water Bottle + Meet the Puddle — the 2-in-1 loop (on → off → snacks), a real photo, six feature icons | custom `product-2in1` (`<loop-steps>`) + `multicolumn` |
| 4 | Reserve Your Ducks — three character cards (no filters, no "9 oz", no role subtitles) + The Original Quack Pack | `featured-collection` without tabs, `card-product` + a bundle `image-with-text` |
| 5 | Duck Finder — "Not Sure Which Duck Is Theirs?", one question | custom `duck-finder` |
| 6 | Lifestyle photos — the client's newest shots first | custom `scrapbook-gallery` |
| 7 | The First Flock — the invitation + benefits (placeholder) | custom `reserve-promo` |
| 8 | From Our Family to Yours — founder video slot | `video` (poster: founders photo) |
| 9 | FAQ — the client's ten questions | `collapsible-content` |
| 10 | Final call to action | `rich-text` + button |
| 11 | Email sign-up (secondary, tag `prelaunch-lead`) | `newsletter` |

**Photos:** the newest set (`life-*`, `puddle-off-photo`) is the client's December shoot. Like the October set, every frame shows the **sample** sleeve with the early green duck mark — usable for now, to be replaced once the production bottles are photographed.

## Reservation page

Buy box (gallery in the chosen duck's colour, duck picker, what the $1 gets you, email, $1 button) → How it works in three steps (reserve for $1 → first pick on launch day → pay the rest, get your bottle) → what you're reserving → founders → FAQ → email-only signup → footer.

## Reservation mechanics (recommended)

- **A $1 product** ("Duck Reservation") on the `product.reserve` template. The $1 then goes through native Shopify checkout, Shop Pay included, with no app needed.
- **Variants = duck preference** (Vincey / Chi Chi / Goosey / All three). That way the choice is recorded on the order.
- **Shopify Flow:** order paid → tag customer `reserver` → Shopify Email or Klaviyo segment. On launch day, that segment gets the launch link first.
- **Email-only signups** (the "Not ready to reserve?" band) are tagged `prelaunch-lead`. This gives the team two separate audiences: likely backers and warm leads.
- **Refunds** go through Shopify admin. The refund policy page must cover the reservation before it goes live.
- **Indexing:** if the client wants the page kept out of search, add `{% if template.suffix == 'reserve' %}<meta name="robots" content="noindex">{% endif %}` to `theme.liquid`. (Both prototype pages are noindex either way.)

## Open items: need client confirmation

Added with the Dec 2026 feedback:

- What the $1 reservation actually gets (benefits, launch offer, "founding-member surprise").
- What "launch day" means — Kickstarter going live, the web store, or shipping — and how the $1 is handled with a pledge.
- The founder video (and whether it lives here or on the confirmation page).
- The Original Quack Pack offer and price; whether The Quack Pack book joins "Coming soon".
- Product specs and claims (9 oz, insulated stainless steel, food-safe Puddle).
- Photos of the production bottles, a snacks-in-the-Puddle photo, a sleeve-off demo clip.

Carried over:

These are also outlined on the pages themselves (orange button, bottom left).

1. Deposit: $1. Still to confirm: whether it's refundable, and the terms.
2. How the $1 is credited toward the final price (the flow says "pay the rest").
3. The early-bird incentive (discount or reward).
4. Launch date.
5. Fulfilment timeline (the meeting said "several months after the campaign").
6. Limit per customer / multiple reservations.
7. Retail price of each bottle (the cards say "Launch price announced soon").
8. Trio bundle: this is our proposal. Offer and price not confirmed.
9. Add-ons from the meeting (theme song, stickers, hats, merch): which ones sell in Shopify.
10. Personalized Puddle: personalization is currently held back on the main site.
11. Snack-holder claim: waiting on the client's written food-contact approval.
12. Refund policy page, which must cover the reservation.
13. Whether the reservation page is indexed by search engines.

## Assets

`assets/img` and `assets/video` hold copies of the main site's optimised images and gallery clips. `assets/fonts` holds Bangbang. Icons are Phosphor (regular), inlined as an SVG sprite at the top of each page.
