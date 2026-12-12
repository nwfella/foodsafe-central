# 🛡️ FoodSafe Central

US food recalls &amp; safety alerts from **two federal agencies in one searchable dashboard** —
FDA food recalls plus USDA FSIS recalls (meat, poultry, processed egg products), which FDA does not cover.

**Live:** https://nwfella.github.io/foodsafe-central/

## What it does

- **Search-as-you-type** across brand, product, hazard, UPC and lot codes
- **Five radio "views"** at the top — *Active recalls · Published in the last 7 days · FDA · USDA FSIS · All recalls* — **one card at a time (issue #1)**. Each card is a *complete scope*, so the number printed on it always equals the rows you get: the FDA card really returns 1,377 (it used to return 510 while claiming 1,377). Picking a card also re-buckets the timeline; refining a view-owned dimension shows an honest **custom** badge instead of falsely leaving a card selected; radio dots (not checkboxes), EN/FR tooltips and arrow-key navigation
- **Filters** for agency (FDA / USDA FSIS), classification (Class I / II / III / not stated), status (active by default) and distribution region
- **Quick chips** — last 7 days, last 30 days, Class I only, allergens, pathogens, reset
- **Detail view** per recall: hazard, dates, distribution, product &amp; codes, plain-language action, the **raw official text** the parsed fields came from, and a link to the official notice
- **12-month timeline** (canvas) of recalls per month, split FDA vs USDA FSIS, re-bucketed to whatever filter is active (its header names the scope, e.g. `12 months · 37 recalls · AK`)
- **Click a bar to filter to that month** — the selected column is ringed and the other months dim, the header shows `selected May 2026`, and a `✕ May 2026` pill (or clicking the same bar again, or ↺ Reset) goes back to the whole date range; the 12-month context always stays on screen so a month can be un-picked
- **4 colour themes** — Pantry (dark), **Chartreuse**, Paper (light), Berry — picked from swatches, remembered in `localStorage`
- **Zero runtime fetch** — data is baked into `index.html` at build time, so the page works on locked-down/IT-managed machines where `fetch`/XHR is blocked
- A **no-JavaScript snapshot** (counts + newest notices with official links) is baked in too
- Refreshed **once every 24 hours** by GitHub Actions (plus an optional local watchdog job)

## Data sources

| Source | Coverage | Method | Status |
|---|---|---|---|
| [FDA openFDA food enforcement](https://open.fda.gov/apis/food/enforcement/) | FDA-regulated foods (everything except meat/poultry/egg) | REST API, structured, 12-month window | ✅ live |
| [USDA FSIS recall notices &amp; public health alerts](https://www.fsis.usda.gov/recalls) | Meat, poultry, processed egg products | FSIS blocks datacenter traffic at its CDN edge (HTTP 403 from GitHub runners *and* from residential curl), so notices are indexed from the Google News feed filtered to `site:fsis.usda.gov`, then deep links are rebuilt with FSIS's own URL slug rule and verified against the Wayback CDX archive | ✅ live |
| CFIA (Canada) | Canadian recalls | — | 🔜 not in scope |

No secondary aggregation — every record traces back to a government notice.

### Notes on FSIS records

- FSIS does not expose a public API, and its site returns **403** to automated clients. The collector therefore reads the official *headline*, *publication date* and *notice path* from Google's index of `fsis.usda.gov`.
- Deep links are reconstructed with FSIS's pathauto slug rule (ASCII lowercase, words ≤2 characters dropped, greedily filled to 84 characters) — verified 20/20 against archived notice URLs — and each link is additionally checked against the Wayback CDX archive when a snapshot exists (`slug_verified`).
- FSIS states the recall **class inside the notice body**, so FSIS records show "Class n/a" with the class noted in the detail sheet rather than inventing a classification.

## Official links — what each record links to, and why

Every record carries a `link_kind` so the UI can label the link honestly:

| `link_kind` | Meaning | Which records |
|---|---|---|
| `official` | a **verified deep link to that specific notice** | USDA FSIS notices whose exact URL is confirmed in the Wayback CDX archive (exact or strict ≥0.90 near-match, within a ±75-day snapshot window) |
| `list` | the **official recall list** for that agency | every FDA record, plus FSIS notices not yet archived |

**Why FDA records link to a list.** openFDA's food-enforcement records contain **no URL field**, fda.gov's recalls table export (`/datatables-data`) carries no URLs, and the page's search parameter is not honoured (`?search=…` renders an empty result — a soft 404). Rather than fabricate a deep link, the record links to the official FDA recalls list, where the newest recalls appear first and the table has its own in-browser search. Each such record also carries a `search_url` ("Search for this notice ↗") that pre-fills a site-scoped web search.

**Why FSIS deep links are verified, not computed.** FSIS returns HTTP 403 to every automated client (including GitHub runners), so notice URLs cannot be discovered by crawling. They also *cannot be computed reliably*: FSIS slugs keep editors' quirks (apostrophes folded in, `Inc.` producing a double hyphen, `-0` de-duplication suffixes). The collector therefore reproduces the slug, then **only ships it if the archive proves that exact URL existed** within a sane date window of publication; otherwise the record falls back to the official FSIS list. Newly published notices are usually archived within days, so the daily refresh upgrades them to deep links automatically.

`meta.links` reports the split (`official_deep` / `agency_list`) on every build, and the verification gate fails the build if any record ships an unverified FSIS slug, an invented FDA URL, or a non-agency host.

## Architecture

```
GitHub Actions (daily, 09:00 UTC)          GitHub Pages (static)
┌──────────────────────────────┐           ┌────────────────────────────┐
│ build_data.py (stdlib)       │  commit   │ index.html (1 file,        │
│  openFDA ─┐                  │──────────▶│  zero-dep, baked data,     │
│  FSIS ────┴─▶ normalize      │           │  4 themes, timeline)       │
│ bake.py   → index.html       │           │ data/recalls.json          │
└──────────────────────────────┘           └────────────────────────────┘
        ▲
        └── local watchdog (Hermes cron, daily): MONITOR ONLY — reads `origin/main` and the live
            page, stays silent when both are fresh, and triggers this workflow if the data is
            older than 30 h. It never commits, so there is exactly one writer.
```

- `build_data.py` — fetch + normalize both agencies (UPC/lot/expiry parsed from free text, hazard classification, lifecycle status, per-agency meta)
- `bake.py` — splices the JSON and a static summary into `template.html` → `index.html` (idempotent; both marker pairs persist)
- `scripts/verify_site.js` — jsdom boot + interaction gate: baked payload, stat tiles, card indices resolving to records, search/filter narrowing, theme switching + persistence, canvas bars drawn, attribution present, no boot error
- `.github/workflows/refresh.yml` — daily 24 h refresh, commits only on change

## Development

```bash
python build_data.py --out data/recalls.json   # collect (FDA + USDA FSIS)
python bake.py                                 # bake into index.html
npm install && node scripts/verify_site.js     # verified gate (28 checks)
python -m http.server 8931                     # serve locally
```

## Attribution

🤗💚🧡❤️ Made with hugs and hearts for **Lil Mandalay**.

## Disclaimer

Independent project — not affiliated with the FDA, USDA or any government agency.
Recall databases are never complete: a product with no matching recall here is **not** confirmed safe.
Brand, lot and UPC values are parsed from official text — always check the linked official notice.

## License

MIT
