# AR Electricians — Redesign Concept (MoinWeb demo)

**Unsolicited redesign concept by MoinWeb — not the official website of AR Electricians.**
Demo by [MoinWeb](https://moinweb.info). Nothing here is affiliated with or endorsed by AR Electricians.

## What this is

A 3-page modern redesign concept (home, about, contact) built to show the business
owner what their website could look like. Local files only — no repo created, nothing
pushed, nothing deployed.

- `index.html` — hero, services, why-us, 4-step process, real customer quotes, FAQ
- `about.html` — the electrician, a public-record timeline, areas served
- `contact.html` — NAP + hours, demo enquiry form (opens a `mailto:` draft; nothing is sent or stored)
- `styles.css` — shared stylesheet
- `assets/images/` — the business's own photos, downloaded from its official Facebook page (see Photos below)
- `netlify.toml` — `publish = "."`

## The official site was DOWN

`https://arelectricians.co.uk/` was re-checked on **30 Nov 2026** (browser.open) and
**still failed to load** — DNS/connection error, the same failure as the earlier check
that day. This demo was therefore built **only from verified public sources** listed
below. No content was taken from the official site. The only photos used are the
business's own Facebook images, downloaded as local files (see Photos below) —
nothing hotlinked, no stock photos, no other business's photos.

## Sources (all checked 30 Nov 2026)

| Fact | Source |
|---|---|
| Name, address 1 Bushey Road, London E13 9EN; phone 07984 529093; emails atiqur@arelectricians.co.uk + armuhon@gmail.com; owner "MD ATIQUR RAHMAN, NICEIC Approved Electricians"; NICEIC Approved Contractor / Domestic Installer / NAPIT; full service list | Official Facebook page flyer, posted 8 & 17 Nov 2026 — facebook.com/ARElectricians |
| EV charger installation (filmed job) | Facebook reel, 28 Aug 2026 — facebook.com/reel/29179815888275501 |
| 5.0 rating, 10 reviews; hours Mon–Tue 9:00–20:00, Wed–Sat 9:30–20:00, Sun closed; 3 review quotes used verbatim | Birdeye — reviews.birdeye.com/ar-electricians-170984546928936 (profile unclaimed) |
| 5.0 rating, 5 reviews; same NAP/hours; "Job well done. No fuss. Reasonable price." | Your Local Guide — yourlocal.guide (Leytonstone listing) |
| 5.0/5 on Google; nearest station Upton Park 0.43 miles | hampsteadvillagelondon.com listing |
| AR ELECTRICIANS LTD, Company No. 17085444, incorporated 11 Mar 2026, registered office 1 Bushey Road, London E13 9EN, SIC 43210, status Active | Companies House records via bringo.co.uk / companyinspect.com |
| Joined Jan 2023 as a sole trader, London | MyJobQuote — myjobquote.co.uk/t/ar-electricians |
| Yell listing at 1 Bushey Rd (no reviews); second older listing at 3 Silver Birch Gardens, East Ham E6 3SX | yell.com |

## Unverified / deliberately left out

- **NICEIC/NAPIT live status** — approvals are shown as printed on the business's own
  flyer; the live NICEIC/NAPIT registers were not checked. The demo says so and tells
  visitors to ask for the scheme card.
- **Second Yell address (3 Silver Birch Gardens, East Ham, E6 3SX)** — conflicts with
  the Bushey Road address used everywhere else. Flagged on the About page; not used as
  the business address.
- **Prices** — the business publishes none; the demo lists no prices and says quotes
  follow a visit or photos.
- **Response times** — one review mentions arrival "within 30 mins" once; the demo does
  not turn that into a guarantee.
- **"Founded" year** — not claimed. The timeline gives the dated facts instead
  (sole trader on MyJobQuote Jan 2023; Ltd incorporated 11 Mar 2026).
- **Photos** — see the Photos section below. The business's own Facebook photos are
  used with source captions; no stock photos, no other business's photos, nothing
  hotlinked.

## Photos (added 30 Nov 2026)

Two photos from the business's own official Facebook page (facebook.com/ARElectricians),
downloaded as local files — never hotlinked, never stock, never another business's:

| File | Shows | Source |
|---|---|---|
| `assets/images/team-hoodies.jpg` (720×720, 47 KB) | Three team members from behind in navy "AR ELECTRICIANS 07984 529093" hoodies | Facebook page profile photo — `graph.facebook.com/arelectricians/picture?width=720&height=720` (public page-picture endpoint; image itself served from the page's own `scontent` CDN) |
| `assets/images/service-flyer.jpg` (509×720, 50 KB) | The business's service flyer: logo, NAP, NICEIC/NAPIT logos, MD Atiqur Rahman's portrait, full service list | Opening frame of the 28 Aug 2026 EV charger reel — facebook.com/reel/29179815888275501 (same flyer design as the 8 & 17 Nov 2026 flyer posts) |

Placement: flyer next to the Services list (index) and with the contact details
(contact); team photo in the About hero. Both carry descriptive alt text and a
source caption on the page.

Not obtained: the 8 & 17 Nov flyer post image files themselves — Facebook's post
pages return no downloadable image URL without login (the post plugin endpoint
returns 400), and image search returns other businesses' flyers, not this one.
The reel frame carries the identical flyer, so no further attempt was made.

## Design direction

"Industrial blueprint / workshop ledger": paper `#F6F2E9`, ink `#141518`, signal amber
`#F5A300` (a nod to the business's own red/yellow flyer, used sparingly), Archivo display
+ IBM Plex Mono labels. Editorial asymmetric layout, numbered sections, staggered
scroll reveals (IntersectionObserver), hover micro-interactions, `prefers-reduced-motion`
respected, custom SVG line icons only, zero emoji.

## Pre-publish self-review (skill checklist)

- [x] No generic AI-template section; asymmetric service grid, split hero, marquee strip
- [x] Zero emoji; all icons custom SVG, consistent stroke
- [x] Copy specific and real; no invented numbers, reviews or prices
- [x] Staggered reveals, hover states, reduced-motion respected
- [x] Display/body type pairing (Archivo + IBM Plex Mono), clear scale
- [x] Mobile-first; grids collapse at 900px/560px; no horizontal scroll expected
- [x] One h1 per page, semantic HTML5, focus states, labelled form fields, aria on accordion
- [x] Unique title/meta/OG + JSON-LD (Electrician) per page; internal links valid
- [x] Disclaimer banner + footer on every page, with link to moinweb.info
- [x] No copied text blocks; photos are the business's own, downloaded locally, never hotlinked
- [ ] Live verification after Netlify publish (parent agent to arrange — not done here)
