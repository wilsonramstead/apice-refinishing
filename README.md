# Apice Refinishing — demo site (wave 92, index 8)

Built 2026-08-30. Live demo: https://wilsoninnovations.net/apice-refinishing/
Repo: https://github.com/wilsonramstead/apice-refinishing

Status: demo / unpitched. `<meta name="robots" content="noindex, nofollow">` sits in `<head>` with a
removal comment directly above it. Delete that line when the site goes live.

---

## *** FIRST FURNITURE-REFINISHING BUILD IN THE PORTFOLIO ***

New trade lane. Deliberately separated from the two adjacent lanes already in `websites/`:

| lane | sibling | why this build is not that |
|---|---|---|
| upholstery (fabric) | `constable-upholstery`, `bizzy-bs-upholstery`, `aidans-upholstery`, `schramek-and-sons-upholstery` | Constable is plum + brass on linen; this build has **zero plum/pink** and the story is wood/finish, not fabric. |
| cabinet refinishing (kitchens) | `kc-cabinet-refinishing` (Polk, wave 77) | That is a Tier-2 light-glow build with an aurora, a raised-cabinet-panel motif and a dark→light "transformation" narrative. This is **Tier 1 Clean Slate**, no aurora, no glass panels, and the motif is quartersawn grain striation. Zero shared hexes. |
| walnut palettes elsewhere | `cutcraft-barbershop` (walnut on paper) | Different trade, different hexes; here walnut is the **material**, not a barber-shop mood. |
| copper/brass hairlines | `kevinstone-granite`, `constable-upholstery` | Accent here is a **french-polish shellac gold** (`#B8862A`), not copper and not their brass. |

## Business facts (all from the Google Business Profile / manifest — nothing invented)

- **Owner: Ken.** Named in three of the five reviews *and* corroborated by photo attributions
  (see attribution mining below).
- Phone **(941) 457-1240** — matched against the manifest; used in all display text, `tel:`, `sms:`
  and JSON-LD.
- Hours **Mon–Fri 8:00am–3:00pm, Sat/Sun closed** — printed exactly as the GBP has them.
- Rating **4.9 / 16 Google reviews** — stated **once** on the page (hero trust chip) and once in
  JSON-LD. Small book, presented plainly, not repeated.
- **No street address on the page.** 18392 Blanche Ave is a residential-grid address, so the site
  uses service-area framing: "the shop is in Port Charlotte", in-home repairs across Port Charlotte,
  Punta Gorda and North Port. JSON-LD carries locality/region/postal only — no `streetAddress`.
- `website_status`: **NONE.** Re-verified at build time by a live Places API call — `websiteUri` is
  absent from the place record. Manifest's obvious-domain probe came back all-free.

## Reviews used

Four cards in a **2-column desktop grid** (1-column mobile), verbatim, first name + last initial,
no dates, no fabricated cards:

- **Jason** — "…I had Ken refinish a few pieces of furniture some older things that I have inherited…"
- **Terry C.** — the 30-minute in-home swivel-rocker repair.
- **Marilyn M.** — color change on multiple tables + finish repair on a large desk. (Her "Apiece"
  spelling is hers; left verbatim.)
- **Jamison T.** — "Only one I'd trust for anything in my house".

**Amy C.** is not in the grid — her line is the full-width pull quote directly under the hero, so
every review appears exactly once:

> "Have trusted him with pieces my grandparents had. Restored back to beauty."

That quote is the emotional spine of the build and the reason the H1 is *"Refinishing for the pieces
you keep."*

## Images — 100% the business's own photos. No stock, no Unsplash.

All ten GBP photos were pulled and **eyeballed individually** (EYEBALL-ALL-TEN). Nine are used; the
tenth is used as the "before" half of the before/after pair. Sources, in file order:

| file | what it is | treatment |
|---|---|---|
| `img/hero-bookcase.jpg` | antique oak bookcase, glass doors | top 190px cropped |
| `img/before-secretary.jpg` | slant-front desk, dull + scratched | as pulled |
| `img/after-secretary.jpg` | **the same desk**, refinished | as pulled |
| `img/koa-tables.jpg` | two figured-hardwood low tables, full gloss | top cropped |
| `img/deco-chest.jpg` | waterfall-front chest, book-matched veneer | top 430px cropped |
| `img/chest-red.jpg` | serpentine chest, red finish | top cropped |
| `img/chest-white.jpg` | **same chest**, antique white, hand-distressed | top cropped |
| `img/drop-leaf-table.jpg` | drop-leaf pedestal table | top cropped |
| `img/blanket-chest.jpg` | blanket chest, molded base | top cropped |
| `img/rattan-set.jpg` | rattan set back in a customer's home | top cropped |

All re-encoded with PIL, progressive JPEG, **every file ≤ 300KB**.

### Checks run on every photo

- **Third-party brand removal (foreign-brand rule).** Three photos carried supplier branding in the
  background and were **cropped until it was gone**: a Yukon-branded workbench carton behind the oak
  bookcase, a Lenmar Ultralaq can and a finish-supply shelf behind the waterfall chest, and shop
  clutter above the red/white chests. Re-opened after cropping to confirm removal.
- **GPS / timestamp / address watermarks:** none present in any of the ten.
- **Foreign-business check:** every shot is inside the same metal-building shop (same floor, same
  bench, same door) or in a customer's home. No other business's signage or street numbers anywhere.
- **House numbers:** none visible in the in-home shot — nothing needed blurring.
- **Painted-phone check:** the pull contains **no signage, no vehicle and no painted phone number**,
  so there is nothing to contradict (941) 457-1240. Also means there is no logo to work from — see
  call items.
- **Alt-text truth:** every `alt` describes what is actually in the frame; wood-species guesses were
  stripped out of the copy (only "oak" survives, and only on the hero where the ray fleck is plain).

### *** PHOTO-ATTRIBUTION OWNER-MINING (standard since w91) ***

The GBP photo `authorAttributions` returned **two real names**:

- **Ken Apice** — one photo. Confirms the owner named in the reviews.
- **Beth Apice** — five photos. Second person on the account; likely posts the shop's work.

So a cold call can open with **Ken** by full name, and if a woman answers, **Beth** is very probably
the right name to use. This did not come from the reviews — it came from the photo metadata.

### Before/after

The one genuine matched pair in the set: the same serpentine-front slant desk, hazed and scratched
in one frame, deep and even in the other — same drawer profile, same brass pattern, same claw foot.
Presented plainly as Before / After. The red and white chests are the **same piece in two colors**
(the color-change service Marilyn M. describes), captioned without asserting which came first.

## Design

**Tier 1 — Clean Slate**, on a warm timber ground. Heirloom-atelier calm: linen canvas, walnut ink,
one shellac-gold hairline as the only accent.

| token | hex | role |
|---|---|---|
| `--linen` | `#FAF4EA` | page ground |
| `--linen-2` | `#F0E6D1` | tinted bands |
| `--linen-3` | `#E9DCC6` | deep tint / rules |
| `--paper` | `#FEFAF2` | cards, header glass |
| `--ink` | `#2B1C10` | walnut-black text |
| `--ink-2` / `--dim` / `--faint` | `#4C3826` / `#6E5A45` / `#94806A` | text ramp |
| `--walnut` / `--walnut-dp` / `--walnut-lt` | `#6A3F22` / `#3E2413` / `#8A5730` | primary buttons, accents |
| `--shellac` / `--shellac-hi` / `--shellac-dp` | `#B8862A` / `#DFB661` / `#8C641A` | french-polish gold hairline |
| `--hair` | `#D9C7A9` | hairline borders |

**Every hex above was grepped against `websites/*/index.html` and `templates/*/index.html` before
use. All fourteen return zero hits.** Four earlier candidates (`#FAF4E9`, `#F2E9D8`, `#FFFBF3`,
`#F1E8D6`) did collide and were replaced.

**Trade signature:** every tinted band carries `.grainy` — a repeating 94° linear-gradient of
hairline walnut stripes at 2.8–5.5% alpha, reading as quartersawn grain running under the page.
Photo frames use a **french-polish inset**: a gold hairline set 9px inside the frame edge, the way a
polished edge catches light. Radii are deliberately tight (2–4px) — joinery, not blobs.

### Font call — Passions Conflict dropped for **Joan** (wordmark test failed on sight)

The manifest assigned *Passions Conflict* as a wordmark-only slim-calligraphy face with an explicit
escape hatch ("FALLBACK to body-led lockup on sight"). It was **rendered and looked at** before the
build started, at 20 / 28 / 40 / 64 / 96px:

- At **96px and 64px it is genuinely lovely** and does fit heirloom restoration.
- At **20px — the actual header wordmark size — "Apice Refinishing" is an illegible thin scribble.**
  There is no size at which a sticky mobile header can carry it.

Fallback taken, per the citrus-4x4 precedent: display swapped to **Joan** — a Renaissance-flavored
serif, warm, high-legibility, and **used by zero other sites in the portfolio** (grepped). Body is
**Cabin** exactly as assigned. The wordmark is Joan in letterspaced caps over a Cabin locality line.
DESIGN.md's standing ban on script display faces also points the same way.

## Standing rules honored

- Reviews **2-column desktop / 1-column mobile**. Never a 3-column tower.
- **No contact forms.** Phone and SMS only.
- **No fixed/sticky bottom call bar.** The sticky header CTA is the persistent affordance —
  flush right at every width, icon-only ≤600px.
- No "Why Ken" personality section; aggregates are never quote-styled.
- Base `img` rule includes **`height:auto`** (line 57).
- Exactly one footer credit → https://wilsoninnovations.net
- **Zero Unsplash IDs in this build** — the mandated `photo-[0-9]+-…` grep over `index.html` and
  `README.md` returns nothing, so there is no collision surface at all this wave.

## Verified (puppeteer-core + Edge, real viewports, every shot looked at)

- **390 × 844** — H1 exactly **2 lines**, `scrollWidth === clientWidth === 390`, no horizontal scroll.
- **768 × 1024** and **1440 × 900** — no overflow at either.
- **1440 × 900 and 1366 × 768 fold shots** — eyebrow → H1 → sub → CTA pair → trust chip → hero photo
  all visible with **no scroll**.
- **Tap targets:** zero interactive elements under 44px at 390, 768 or 1440.
- **JS disabled:** page renders complete — every `.reveal` section is visible, nothing hidden.
  Reveals are gated behind an added `html.js` class, so no-JS never sees the hidden state.
- All reveals fire on scroll (0 elements left un-revealed after a full scroll pass).
- `prefers-reduced-motion` kills the Ken Burns settle, the reveals and every transition.

---

## Call items for Wilson

1. **Lead with the heirloom line.** Amy C.: *"Have trusted him with pieces my grandparents had.
   Restored back to beauty."* Multigenerational trust **is** the brand — it is on the page as the
   pull quote and it is the pitch.
2. **Ken (and Beth).** Owner is **Ken Apice**; **Beth Apice** posts most of the shop photos. Both
   names came out of the GBP photo attributions, not the reviews.
3. **The in-home lane is underexploited.** Terry C.: swivel rocker kitchen chairs repaired *at the
   customer's home in half an hour*. That's a whole second service most refinishers can't offer and
   nobody can find, because there is no website. The site gives it its own section.
4. **LONGEVITY PROOF (do not put on the site).** The book spans **eight years** — the anchor review
   is from 2018 and the rest cluster 3–11 months old. On the phone that's "you've been doing this a
   long time and there's still nothing to find when someone searches you." Dates stay off the site.
5. **No website, no logo, no signage.** The domain probe came back with every obvious name free, and
   there is no painted phone number or shop sign anywhere in ten photos — so there is no brand asset
   competing with this demo, and no phone/URL mismatch to reconcile. Clean slate in the literal sense.
6. **He already has the photos.** Ten usable shots, several strong before/afters. Ask Ken for the
   originals — the GBP copies are downsampled, and he almost certainly has more pairs on his phone.
7. **Craftsman hours (Mon–Fri 8–3)** are on the site as-is. Call inside them.
