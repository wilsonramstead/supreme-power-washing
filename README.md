# Supreme Power Washing — demo site

Single-page demo build for a real Lakeland, FL pressure washing business. Not live for the client;
published to GitHub Pages as a pitch demo.

- **Slug:** `supreme-power-washing`
- **Wave:** 70 (entry index 8)
- **Built:** 2026-08-21
- **Live demo:** https://wilsoninnovations.net/supreme-power-washing/
- **Tier:** 1 — Clean Slate (light canvas)
- **Fonts:** Goldman (display) + Public Sans (body)
- **Palette:** bright white / soft blue paper (`#F5F9FE`) base, vivid power-blue gradient
  (`#22A7F5 → #0A74E6 → #0B3F86`), graphite ink (`#141A21`) and a graphite footer (`#232B34`).
  Deliberately the LIGHT inversion of the sibling `four-corners-pro-wash` build, which owns the dark
  wet-graphite / deep hydro-blue lane for this trade. The blues are kept distinct (vivid power-blue
  here vs. deep hydro-blue there).

## Provenance of every fact on the page

All business facts come from the wave 70 manifest entry (Google Business Profile pull):
`C:\Projects\wilsonswebsites\wave70_manifest.json`, index 8.

| Fact | Source |
| --- | --- |
| Business name | GBP via manifest |
| Phone `(863) 225-3738` | GBP via manifest — exact, `tel:+18632253738` everywhere |
| Owner name "Matt" | Explicitly evidenced in reviews ("Matt, the owner…") |
| Rating 4.9 / 17 reviews | GBP via manifest |
| Locality (Lakeland / North Lakeland, Polk County) | GBP address, service-area framing only |
| Hours | GBP posts 8:00 AM–5:00 PM seven days; softened on the page to "Monday through Saturday, 8:00 AM to 5:00 PM, with weekend availability" + a confirm-by-phone nudge |
| Services listed | Only services named in the reviews: driveways/walkways, pool decks & patios, paver cleaning **and sealing**, house exteriors |
| Review quotes | Verbatim from the manifest pull, attributed first name + last initial, no dates |

No website, email, license number, founding year, pricing, or warranty is stated — none was available.

### Address handling
The GBP address (3035 Fort Socrum Village Blvd) is residential-adjacent, so it is **not** printed as a
street address anywhere. The page uses service-area framing ("runs out of the Fort Socrum Village area
of North Lakeland"), locality-only JSON-LD (`addressLocality: Lakeland, addressRegion: FL`), and no map
embed.

### Review handling
- Four 5-star reviews are quoted: Ron H., Jay D., Donna K., Dave C.
- Dave C.'s review is quoted as an excerpt with a leading ellipsis. Its opening sentence misnames the
  business as "Extreme Power Washing" (reviewer slip) — **that sentence is not quotable and is not used
  anywhere on the site.** The rest of his review, including the Trident sealant paragraph (which uses the
  correct business name), is quoted verbatim.
- The one 4-star review in the pull is **not quoted**, so no review is shown with a star count it does
  not have.
- The 4.9 / 17 aggregate score card is styled as a stat panel, never as a quotation.

### HARD CONTENT RULE — no plant-safe / eco / gentle-chemical claims
The single sub-5-star review in the pull docked a star because "the chemicals used killed the grass next
to the house." Therefore this site makes **no** plant-safe, eco-friendly, pet-safe, biodegradable,
soft-wash or gentle-chemical claim of any kind, and does not discuss chemicals at all. Anyone editing
this page must keep it that way. (Separately: the landscaping-protection process is a good question for
Wilson to raise on the call — diligence plus a service-improvement gift.)

## Images

Unsplash, hotlinked with sizing params. Mined via headless `puppeteer-core` + Edge against
`unsplash.com/s/photos/<q>?order_by=latest` (site search is bot-blocked to plain fetches). Every ID was
checked against a global dedup grep over `websites/*/index.html`, `websites/*/README.md` and
`templates/*/index.html` immediately before download **and** again immediately before commit — zero
overlap with any sibling build. No `premium_photo-` assets. Each image was viewed at full size before
selection and its `alt` describes what is actually in the frame.

| ID | Used for |
| --- | --- |
| `photo-1787094523866-2556cb09110f` | Hero background + `og:image` — bright two-story home with porch |
| `photo-1785088476795-309266b8a64d` | Driveways & walkways card |
| `photo-1785837105308-56c7583d07db` | Pool decks & patios card |
| `photo-1786077203545-ebd33ca73b95` | Pavers card — paver walkway |
| `photo-1785293130384-7f891b2d6efb` | House exteriors card — clapboard siding |
| `photo-1780571616416-e44643f9f427` | Cleaning-and-sealing section media — poolside patio |
| `photo-1785974040340-7991fefbf76f` | Older-surfaces section media — weathered painted siding |
| `photo-1781183955329-6edb3d53b8d9` | Final CTA background |

## Build notes
- Self-contained `index.html` — inline CSS and JS, no build step, no external assets besides Google
  Fonts and the Unsplash images.
- `<meta name="robots" content="noindex">` plus a `DEMO:` comment — remove both when the site goes live.
- Mobile-first: H1 holds to 2 lines at 390px, zero horizontal overflow at 390 / 1366 / 1440, tap targets
  ≥44px. Hero stack (eyebrow → headline → sub → CTA pair → trust chips) is fully above the fold at
  1440×900 and 1366×768.
- **No fixed/sticky bottom mobile call bar.** The sticky header call CTA is the persistent contact
  affordance.
- Scroll reveals are JS-gated (`.js .reveal`) so the page renders complete with JavaScript off, and are
  disabled under `prefers-reduced-motion`. An IntersectionObserver drives them, with a debounced
  scroll/resize safety sweep so a fast momentum flick cannot leave a section blank.
- Exactly one footer credit: "Website by Wilson Innovations" → https://wilsoninnovations.net
