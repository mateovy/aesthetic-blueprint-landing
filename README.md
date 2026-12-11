# Aesthetic Engineer landing page

Static site. The pages are generated from `src/` by `build.mjs` (no npm dependencies), and the
generated files are committed, so the deploy is still "push the files as they are": a Cloudflare
Worker with static assets (Workers Builds, connected to this GitHub repo) serves `index.html`,
`es/index.html`, `ig.html`, `fb.html`, `privacy.html`, `terms.html`, the `go/` bridges and
`assets/` with no build step on its side. A push to `main` deploys to aesthetic-engineer.com;
a push to any other branch makes a preview at
`https://<branch>-aesthetic-blueprint-landing.mateo-valenciay.workers.dev`.

```
node build.mjs           # build everything (pages, ig/fb copies, stylesheet, evidence photos)
node build.mjs --check   # validate only, writes nothing
```

Needs Node 18+. The stylesheet step runs `npx tailwindcss@3` (downloads it the first time).
Processing customer photos also needs `sips` (built into macOS) and `cwebp` (`brew install webp`).

**Do not edit `index.html`, `es/index.html`, `ig.html` or `fb.html` by hand.** The next build
overwrites them. Edit `src/` and rebuild.

## Where things live

| To change | Edit |
|---|---|
| Price, bump price, "Everything you get" values, page counts, proof numbers, tiers, urgency, author photo placement | `src/config.json` |
| English words | `src/copy/en.mjs` |
| Spanish words | `src/copy/es.mjs` (same keys as English; the build stops if one is missing) |
| Results / testimonials | `src/content/evidence/*.json` |
| Study citations | `src/content/references.mjs` |
| Layout and section order | `src/page.mjs` |
| Page CSS / JS | `src/styles/page.css`, `src/scripts/page.js` |
| Why the copy says what it says | `docs/COPY.md` |

## Change the price

1. Change the price **in Hotmart first**. The page only displays a number; Hotmart is what charges.
2. In `src/config.json`, set `price.amount` (and `bump.amount` if the order bump changed).
3. `node build.mjs`. Every price on both pages, the meta description and the FAQ update together.
4. The share images are pictures, so they don't update themselves. Re-export them:
   `og-template.html` → `assets/og-image.jpeg` and `og-template-es.html` →
   `assets/og-image-es.jpeg` (screenshot at 1200x630, see "Social share images"). Then bump the
   `?v=` on `meta.ogImage` in the copy file so scrapers and caches fetch the new one.

## Proof line ("56+ already have the system")

`config.proof`. Real numbers only, copied from Hotmart by hand: `buyers` is total sales,
`refunds` is total refunds, `asOf` is the date you copied them. The build warns when `asOf`
is more than 30 days old. Set `enabled: false` to hide the line. Since 2026-12-10 the line no
longer shows the refund count (there has been a refund); `refunds` is kept only as a record.

## New Year price (NY-PRICE-2027, until 2027-01-31)

`config.promo`: while `enabled`, every `{price}` on the pages in `langs` (`"en"` and, since 2026-12-11, `"es"`)
shows `promo.amount` ($7), "Everything you get" shows the regular `price.amount` struck through
next to it, a thin strip at the top says "New Year price: $7 (regular $12) · until January 31",
and the meta descriptions end in "until Jan 31". No countdown. Every spot is marked
`NY-PRICE-2027` in the source and in the generated HTML. The build refuses an `endsAt` in the past.
To end it: change the price back in Hotmart, set `promo.enabled` to `false`, `node build.mjs`.
Spanish strip: "Precio de Año Nuevo: $7 (normal $12) · hasta el 31 de enero". Both Hotmart
products (EN and ES) have to go back to $12 when it ends.

## Add evidence (a customer result)

Only real people, with their permission. The build enforces the rest.

1. Get written permission (DM, email) to use their photos, first name or initials, and quote.
   Keep a screenshot.
2. Put their raw photos in `src/content/evidence/originals/`. That folder is in `.gitignore`:
   the raw photos never reach git or the site. Only the processed copies do.
3. Copy `src/content/evidence/_template.json` to `src/content/evidence/<name>.json` (no
   leading underscore; files starting with `_` are ignored) and fill it in:
   - `type`: `"customer"`. (`"author"` is only you, and always shows the label "The author,
     first to run the system". It can never be presented as a customer.)
   - `name`: first name or initials. `time`: the real time it took, per language.
   - `quote.highlight`: one line of theirs, shown big first (e.g. "Ya me había rendido con mi
     físico."). `quote.text`: their full testimonial, word for word; paragraphs separated by a
     blank line (`\n\n`). It shows open on desktop and behind "Read his full story" on phones.
     `quote.lang`: the language they wrote in. `quote.translation.<lang>` holds the
     `highlight` and `text` for the other page, which marks them "Translated from…".
   - No quote yet? Leave `quote` out: the card shows only the photos and the build warns until
     you add their words. Never write words for them.
   - `permission`: `true` only once you have it. `false` keeps them off the page entirely.
   - `permissionNote`: where and when they said yes.
   - `featured: true` also adds them as a slide in the hero carousel.
4. Hiding the face, per photo: `"face": { "mode": "blur" | "crop", "box": [x, y, width, height] }`,
   in % of the photo. `blur` pixelates the face; `crop` frames the photo from below the chin.
   Both happen **in the image file**, so the published photo never contains the face. To read
   the box, run `node build.mjs --grid originals/<photo>.jpg`: it writes a copy with a numbered
   10% grid next to the original.
   Other people caught in the photo (a gym mirror): `"blur": [[x, y, width, height], ...]`, in %,
   pixelates each box the same way. `rotate` (90/180/270) fixes a sideways phone photo. `frame: [x, y, width]` (in %) picks the
   3:4 crop by hand; leave `null` for centred.
5. `node build.mjs`. Photos come out as `assets/evidence/<id>-before-1.webp` etc. (720x960).
   If you already have processed photos, point `photos` at them with `src` instead of
   `original` (that is how `samuel.json` works). A `src` file that doesn't exist yet renders as
   a "Photo coming soon" placeholder and the build warns: don't merge to main like that.

The Results section ("Results, shared with permission.") lists every item with
`permission: true`: the author first, then customers, each labelled
"The author, first to run the system · 18 months" or "Samuel · Customer result · 1 year",
with "Individual results vary and depend on consistency and starting point." underneath.
With no items at all the section is left out; there is no "no testimonials yet" text any more.

`config.authorPhotos.placement`: `"results"` (current) shows your before/after as the author
card in Results; `"story"` puts it back beside "My story" instead.

## Turn on the 3-tier offer (Mark's model, off by default)

1. In Hotmart, create an **offer** on the product for each tier price (Product → Offers). Each
   offer has a code. The tier buttons send it as `off=<code>`, which Hotmart uses to open the
   checkout at that price. Without a code the build refuses to turn tiers on.
2. In `config.tiers.items`, fill `hotmartOffer`, `price`, `features` and `name` for each tier.
   Exactly one tier has `popular: true` (it gets the "Most popular" badge). `decoy: true` is
   just a label for you: the cheap tier that makes the middle one look right.
   `compareAt` shows a struck-through price: only use a price you really charged or will charge.
3. Set `price.amount` to the popular tier's price (used in the sticky bar and the copy).
4. If a tier includes The Testosterone Blueprint, remove it as an order bump from that offer in
   Hotmart, and adjust the add-on wording in the copy, so nobody gets offered it twice.
5. `config.tiers.enabled: true`, then `node build.mjs`. The tiers replace the offer card in the
   hero and in the final offer, each button with its own `utm_content` (`hero-tier-system`, …).

## Urgency (off by default)

Only for a real deadline. `config.urgency`: `enabled`, `endsAt` (ISO date with time zone) and
the text with `{date}`. The build refuses a date in the past, and the line removes itself
in the browser once the date passes.

## Checkout links and UTMs

Every button is a plain link to the bridge (`/go/blueprint/` or `/es/go/blueprint/`) with
`utm_source=landing&utm_medium=web&utm_campaign=blueprint&utm_content=<section>`. The bridge
adds `checkoutMode=10` (the order bump) and `src=tiktok` / `src=tiktok_es`, and forwards the
whole query string to Hotmart. The build refuses to write a page with a button missing any of
those UTMs or pointing at the other language's bridge.

`utm_content` per button, both languages: `sticky`, `hero`, `phases`, `mechanism`, `chapters`,
`results`, `pricing`, `final`. Compared with the version before the rework: `stack`
(the old "Everything you get" section) and `guarantee` (the old guarantee section) no longer
exist, `phases` (How it works) is new, and `results` replaced `social-proof` when the
"No testimonials yet" section became Results. Older Hotmart reports still show the old labels.

The bridges contain the Hotmart product links (`go/blueprint/index.html`,
`es/go/blueprint/index.html`). They are not generated: edit them directly. Inside an iOS
TikTok/Instagram/Facebook browser the bridge shows "open in your browser" instead of
redirecting, because Hotmart's checkout doesn't open there.

## Page structure

1. Hero: carousel (product, author before/after labelled as the author, "no dirty bulk, no
   starving", who it's for, system vs. random advice, guarantee, and last the featured
   customer's before/after, Samuel), proof line, headline, outcomes, offer card, 3 short FAQs
2. The trap (big idea as the headline) · 3. My story · 4. How it works (3 phases + decision tree)
5. Why it works (approved claims + references accordion) · 6. What's inside (8 chapters, 2 free tools)
7. Results · 7b. Timeline ("How soon will you see results?") · 8. For / not for · 9. What not doing it costs · 10. Add-on at checkout
11. Final offer (outcomes, card, guarantee) · 12. FAQ, footer

The carousel is native horizontal scroll with snap points, so it swipes with no JavaScript;
the script only adds the arrows, the dots and the current-slide state.

## Styling and performance

Tailwind is precompiled into `assets/styles.css` by the build. Design tokens are in
`tailwind.config.js`. The build also compiles just the utilities used above the fold and
inlines them in `<head>`, so first paint needs no stylesheet request. That inline CSS sits
**before** the stylesheet link on purpose: it is a subset of `styles.css`, and if it came after,
a plain `.flex-col` there would beat an `sm:flex-row` in the stylesheet.

Motion, all off under `prefers-reduced-motion`: sections that start below the fold fade up
16px once as they come into view (`page.js` adds `.sr`, so with no JS nothing is hidden and the
hero never animates); the timeline steps and the "Why it works" cards (`data-stagger`) follow
each other 80ms apart; the buy buttons (`.cta-glow`) give a faint ring pulse every 4s.

"Everything you get" shows each item's value from `config.valueStack` and adds up the total;
"Today" is `price.amount`. Real values only.

Measured with Lighthouse 12 (mobile, served with gzip like Cloudflare does) on 2026-11-10: performance 96,
accessibility 100 on both pages. The previous version measured 82 / 91 the same way.

## Images

WebP derivatives sized for their rendered width ×2. The hero carousel uses
`assets/carousel/` (mockups at 720 and 1080 wide with `srcset`, small author photos for the
carousel slide). See `assets/README.md` for the rest and the regenerate commands.

## Social share images

`og-template.html` and `og-template-es.html` are the layouts for `assets/og-image.jpeg` and
`assets/og-image-es.jpeg` (1200x630). Both carry the current headline ("Fix skinny-fat in the right
order." / "Sal del skinny fat en el orden correcto.") and the cover; full-size PNGs are in
`assets/originals/og-image-{en,es}.png`. To re-export one:

```
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars \
  --allow-file-access-from-files --virtual-time-budget=3000 --window-size=1200,630 \
  --screenshot=og.png "file://$PWD/og-template-es.html"
sips -s format jpeg -s formatOptions 85 og.png --out assets/og-image-es.jpeg
```

Keep the file small (WhatsApp skips multi-megabyte previews) and bump its `?v=`.

## Offer rules

$12 buys the Blueprint, the 30-day plan and the two Google Sheets. The Testosterone Blueprint
($10) is **not** included: it is the order bump inside Hotmart's checkout. Every mention says
"at checkout" / "al pagar". Copy that lets a buyer think it ships with the $12 turns into a
refund.

## Brand

Strictly monochrome, no accent colours. Playfair Display for headlines (italic for the
emphasized words, written as `<em>` in the copy files), Inter for body text.

## Post-purchase funnel (Hotmart upsell / downsell / thank-you)

Hand-written pages, like `privacy.html`: `build.mjs` does not generate or touch them.

| URL | File |
|---|---|
| `/upsell`, `/es/upsell` | `upsell.html`, `es/upsell.html` |
| `/downsell`, `/es/downsell` | `downsell.html`, `es/downsell.html` |
| `/thank-you`, `/es/gracias` | `thank-you.html`, `es/gracias.html` |

- Hotmart's accept/decline widget goes where `<!-- HOTMART_WIDGET -->` is (one per page,
  inside the `hm-slot` div, keep it on the same line). Paste tracking pixels at `<!-- PIXELS -->`.
- No buy buttons of our own, no fake scarcity, no invented numbers or testimonials.
- Their Tailwind classes are compiled because the files are listed in `tailwind.config.js`;
  `node build.mjs` rebuilds `assets/styles.css` with them.
- Covers: `assets/execution-blueprint-cover-{en,es}.webp` (960 wide) and `-480` versions,
  from `assets/originals/execution-blueprint-cover-{en,es}.jpeg`.
- Preview locally: `python3 -m http.server 8000`, then `http://localhost:8000/upsell.html`.

## Going back

The version before this rework is tagged `pre-mark-v1`. `git checkout pre-mark-v1 -- .`
restores its files.

## What's still missing

- **Proof numbers.** 56 sales / 0 refunds as of 2026-10-25. Update `config.proof` from Hotmart.
- **3-tier mode.** Needs Hotmart offer codes before it can be switched on.
- **`assets/originals/`** is served publicly (the deploy copies the repo). It holds full-size
  author photos. Move it out of the repo if that matters to you.
