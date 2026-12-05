<div align="center">

# 🛍️ Shelfside

**A curated retail app in your pocket — and an AI catalog pipeline behind it.**

Expo / React Native storefront for a small curated retailer: fast catalog browsing, offline-tolerant
cart, QR-driven in-store campaigns, and an AI pipeline that turns a photo of a shelf label into
structured product data a merchandiser can approve in one tap.

[![License: MIT](https://img.shields.io/badge/license-MIT-0b0b0b.svg)](LICENSE)
[![Expo](https://img.shields.io/badge/expo-SDK%2054-000020.svg)](https://expo.dev)
[![React Native](https://img.shields.io/badge/react--native-0.79-61dafb.svg)](https://reactnative.dev)
[![TypeScript](https://img.shields.io/badge/typescript-strict-3178c6.svg)](https://www.typescriptlang.org)
[![Supabase](https://img.shields.io/badge/backend-supabase-3ecf8e.svg)](https://supabase.com)
[![AI](https://img.shields.io/badge/catalog%20AI-Grok%20vision-111111.svg)](https://x.ai)

</div>

> **Reference implementation with synthetic data.** Product names, prices and images in
> `sample_data/` are fictional. No real catalog, customer or order data is included. This repository
> is the **specification and sample data** for the app, not the app itself; see
> [Implementation status](#implementation-status).

---

## Implementation status

`Implemented` — the artefact is in this repository and can be inspected here.
`Verified` — a check was actually run and its result is stated.
`Planned` — described here but **not** present in this repository.
Last checked: 2026-12-05.

| Area | Status | What is actually here / how it was checked |
|---|---|---|
| Catalog pipeline states and audit rules | **Implemented · Verified** | `docs/architecture.md` — state diagram plus per-transition actor rule |
| Synthetic catalog | **Implemented · Verified** | `sample_data/catalog.sample.json` — 12 products, 3 categories, parses as JSON; every brand, price and barcode is invented |
| Extraction contract (typed fields + per-field confidence) | **Implemented · Verified** | `sample_data/extraction.fixture.json` — parses as JSON; `model` is a label, not a recorded call |
| Sample shelf photos | **Not included** | The fixture names `sample_data/labels/label-01.jpg`; bring your own photo to reproduce the step |
| Expo app: navigation, search, cart, checkout, campaigns, push | **Planned** | No app code, `package.json` or Supabase migrations in this repository |
| Grok vision extraction and bilingual copywriting | **Planned** | Only the output schema and a hand-written fixture are here; no xAI call, prompt or response is shipped |
| Catalog QA sweep, in-app assistant | **Planned** | Described only |
| Grok Build as a development tool | **Not evidenced** | No prompts, design history or commit provenance here |

---

## What it is

A small retailer does not need another marketplace. It needs its own shelf, searchable, with
campaign prices that actually match what is hanging on the display — and it needs the person who
stocks the shelf to be able to add a product without a laptop, a spreadsheet and three round trips.

Shelfside is that app, plus the boring parts done properly:

- **Storefront** — category rail, search with typo tolerance, product page with variants, cart,
  checkout hand-off, order status.
- **In-store campaigns** — QR → campaign landing → special price card; every scan is attributable.
- **Catalog ops** — photograph a shelf label; Grok extracts brand, volume, category and claims;
  the merchandiser confirms the diff and publishes. Bilingual copy is generated, then edited.
- **Offline first** — the catalog caches, the cart survives a dead signal, orders queue and retry.

---

## Architecture

```mermaid
flowchart TB
    subgraph App["Expo app (iOS · Android · web)"]
        R[Expo Router<br/>file-based routes]
        Q[Query cache<br/>stale-while-revalidate]
        C[Cart store<br/>offline queue]
        UI[Design system<br/>tokens · 390px first]
        R --> Q --> UI
        R --> C
    end

    subgraph Edge["Supabase"]
        AUTH[Auth]
        PG[(Postgres<br/>RLS · pg_trgm search)]
        ST[(Storage<br/>product images)]
        FN[Edge functions]
    end

    subgraph AI["Catalog pipeline (async)"]
        UP[Photo upload] --> EXT[Grok vision extraction]
        EXT --> VAL[Schema validation]
        VAL --> DRAFT[Draft row]
        DRAFT --> REV{Merchandiser review}
        REV -- approve --> PG
        REV -- edit --> EXT
        GEN[Grok copywriter<br/>EN + KO] --> DRAFT
    end

    App --> AUTH
    App --> PG
    App --> ST
    App --> FN
    FN --> UP
    ST --> UP
```

### The catalog pipeline in detail

```
photo → vision extraction → candidate JSON → schema check → merchant diff → publish
                                    │
                            confidence per field
                                    │
                    low confidence → "needs a second look" badge
```

- **Extraction** returns a typed object (`brand`, `line`, `volume`, `barcode`, `category`,
  `claims[]`, `ingredients_summary`, `image_box`) with per-field confidence.
- **Never auto-publish.** Even at 0.99 confidence the row waits for a human; the diff screen shows
  exactly what the model inferred from the photo versus what is already in the catalog.
- **Barcode wins.** If a barcode already exists in the catalog, the pipeline attaches the new photo
  to the existing product instead of creating a duplicate.

---

## Features

| Area | Detail |
|---|---|
| Navigation | Expo Router, typed routes, deep links for campaigns (`shelfside://c/…`) |
| Search | `pg_trgm` similarity + category filters; results cached for 10 minutes |
| Product page | Variant selector, stock hint, "where to find it" in-store aisle |
| Cart | Persisted locally, optimistic updates, server reconciliation on reconnect |
| Checkout | Hosted payment page hand-off, idempotency key per order attempt |
| Campaigns | QR → campaign price, attribution stored per scan, expiry enforced server-side |
| Admin (in-app) | Photograph → extract → diff → publish, no laptop required |
| Push | Order status and campaign expiry via Expo Notifications |
| Accessibility | Dynamic type, 44pt touch targets, contrast-checked tokens |

---

## How Grok / xAI fits in

**Status:** in this repository Grok appears as a design decision. The vision extraction, the copy
pass and the QA sweep are **Planned**; the only Grok-shaped artefact here is the target schema and a
hand-written fixture (see [Implementation status](#implementation-status)).

- **Label → structured product, from a phone photo.** Grok vision reads the actual shelf label
  (bilingual packaging, small print, reflective foil) and returns the typed candidate JSON. This
  replaces a manual data-entry loop that used to take minutes per SKU.
- **Bilingual copy that sounds like the brand.** A second Grok call writes the short description and
  campaign line in English and Korean from the structured fields, following a tone sheet; the
  merchandiser edits rather than writes.
- **Catalog QA sweep.** Once a week, Grok compares the published catalog against campaign sheets and
  flags mismatches ("price card says 15% off, catalog says 10%").
- **In-app assistant.** "What fits oily skin under $15?" is answered over retrieved catalog rows,
  with every claim linked to a product the store actually stocks — no hallucinated SKUs.
- **Grok Build for the app itself (working method, not shipped).** The intent is that screens,
  design tokens and the extraction schema are drafted and reviewed with Grok Build. The schema is
  visible in `sample_data/extraction.fixture.json`; the prompts and review history are not in this
  repository.

---

## Quickstart — reference stack (not runnable from this repository)

> **What this is.** The steps show how the full app is assembled. This repository ships the sample
> catalog, one extraction fixture and the architecture note; there is no `package.json`, no
> `supabase/` migration set and no `.env.example`, so `npm install` is where it stops.

```bash
git clone https://github.com/niceimp-D/shelfside.git
cd shelfside
npm install

cp .env.example .env            # EXPO_PUBLIC_SUPABASE_URL / ANON_KEY
cp sample_data/catalog.sample.json supabase/seed/catalog.json
npx supabase start && npx supabase db reset

npx expo start                  # press i / a / w
```

Run the catalog pipeline offline against the sample photo set:

```bash
npm run catalog:extract -- sample_data/labels/label-01.jpg --dry-run
# → prints the candidate JSON + per-field confidence, writes nothing
```

In the target implementation the extraction call is stubbed when `XAI_API_KEY` is unset, using a
fixture shaped like `sample_data/extraction.fixture.json`. That stub and its CLI are **Planned** and
not shipped here.

---

## Repository layout

```
.
├── sample_data/
│   ├── catalog.sample.json       # 12 fictional SKUs with variants + campaign prices
│   └── extraction.fixture.json   # deterministic vision output for offline dev
├── docs/
│   └── architecture.md           # pipeline states, schema, offline rules
└── README.md
```

---

## Sample catalog record

```json
{
  "sku": "SS-1001",
  "brand": "Northlight",
  "name": "Daily Barrier Moisturiser",
  "volume_ml": 50,
  "barcode": "8800000000017",
  "category": ["skincare", "moisturiser"],
  "claims": ["fragrance-free", "ceramide"],
  "variants": [{ "id": "SS-1001-50", "label": "50 ml", "price": 12.5, "stock": 24 }],
  "campaign": { "id": "CMP-01", "label": "Shelf card: 15% off", "ends_on": "2026-12-31" },
  "copy": {
    "en": "A light ceramide cream for a barrier that has had a long week.",
    "ko": "지친 피부 장벽을 위한 가벼운 세라마이드 크림."
  }
}
```

---

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| App | Expo SDK 54, React Native, TypeScript strict | One codebase, native feel, over-the-air updates |
| Navigation | Expo Router | File-based routes, typed deep links |
| Data | Supabase (Postgres + Storage + Auth) | RLS keeps price/stock writes server-side |
| Cache | TanStack Query + AsyncStorage persister | Instant cold start, offline tolerance |
| Search | `pg_trgm` | Typo-tolerant without another service |
| AI | xAI Grok (vision + text) via edge function | Keys stay server-side; per-field confidence |
| CI | EAS Build + GitHub Actions | Preview builds per PR |

---

## Honest limitations

- This is a storefront, not a marketplace: one tenant, one currency per deployment.
- Payments are a hosted-page hand-off; card data never touches the app (PCI scope stays small).
- Offline cart conflict resolution is last-write-wins per line, which is fine for one shopper and
  wrong for shared carts (not supported).
- The extraction pipeline is only as good as the photo. Glare and angle are the top failure causes;
  the UI asks for a retake instead of guessing.

## Roadmap

- [ ] Shelf audit mode: photo a whole shelf, get a planogram diff
- [ ] Multi-currency and per-store stock
- [ ] Personalised campaign cards from purchase history

## License

MIT — see [LICENSE](LICENSE).
