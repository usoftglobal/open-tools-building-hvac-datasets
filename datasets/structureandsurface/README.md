---
license: cc-by-4.0
language:
- en
task_categories:
- tabular-classification
- question-answering
pretty_name: "Structure & Surface — Building Materials & Architectural Systems Product Specs & Buying Guides Dataset"
tags:
- open-data
- product-specifications
- buying-guides
- price-benchmarks
- building-materials-architectural-systems
- structureandsurface
configs:
- config_name: products
  data_files:
  - split: train
    path: products.csv
---

# Structure & Surface — Building Materials & Architectural Systems Open Specs & Buying Guides Dataset

Structured open dataset of verified product entities, observed USD market price bands, technical attributes, and buyer-intent Q&A guides for **Building Materials & Architectural Systems**, curated from [Structure & Surface](https://structureandsurface.com/en).

- **Canonical Source:** [structureandsurface.com](https://structureandsurface.com/en)
- **Live Buying Guides Hub:** [https://structureandsurface.com/en/guides](https://structureandsurface.com/en/guides)
- **Live Reviews Index:** [https://structureandsurface.com/en/reviews](https://structureandsurface.com/en/reviews)
- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)
- **Snapshot Date:** `2026-12-18`

## Dataset Summary

| Metric | Value |
| :--- | ---: |
| Vertical Domain | Building Materials & Architectural Systems |
| Active Taxonomy Categories | 14 |
| Product Entities Exported (`products.csv`) | 178 (of 178 active in source) |
| Buying Guides Exported (`buying_guides.json`) | 250 (of 2,594 live in source) |
| Observed Median Price Span | $0.99 – $39,999.00 USD (median $46.20) |

## Category Coverage

| Category | Live Buying Guides | Active Product Entities |
| :--- | ---: | ---: |
| [Prefab & Modular Buildings](https://structureandsurface.com/en/guides/prefab-modular-buildings) | 370 | 15 |
| [Plumbing Fixtures & Sanitary Ware](https://structureandsurface.com/en/guides/plumbing-fixtures-sanitary-ware) | 294 | 26 |
| [Flooring, Tile & Stone](https://structureandsurface.com/en/guides/flooring-tile-stone) | 284 | 8 |
| [Coatings, Sealants & Construction Adhesives](https://structureandsurface.com/en/guides/coatings-sealants-construction-adhesives) | 258 | 22 |
| [Insulation, Drywall & Ceiling Systems](https://structureandsurface.com/en/guides/insulation-drywall-ceiling-systems) | 227 | 7 |
| [Doors, Windows & Architectural Hardware](https://structureandsurface.com/en/guides/doors-windows-architectural-hardware) | 205 | 49 |
| [Scaffolding, Formwork & Temporary Works](https://structureandsurface.com/en/guides/scaffolding-formwork-temporary-works) | 186 | 6 |
| [Roofing, Gutters & Waterproofing](https://structureandsurface.com/en/guides/roofing-gutters-waterproofing) | 182 | 13 |
| [Lumber, Panels & Composites](https://structureandsurface.com/en/guides/lumber-panels-composites) | 180 | 5 |
| [Architectural Metal, Glass & Railings](https://structureandsurface.com/en/guides/architectural-metal-glass-railings) | 120 | 7 |
| [Cement, Concrete & Masonry](https://structureandsurface.com/en/guides/cement-concrete-masonry) | 102 | 7 |
| [Exterior Cladding & Facade Products](https://structureandsurface.com/en/guides/exterior-cladding-facade-products) | 92 | 3 |

## Sample Benchmarked Products (`products.csv`)

| Product | Category | Observed Price Band (USD) | Active Offers | Key Specifications |
| :--- | :--- | :---: | ---: | :--- |
| Philips Home Access 4200 Series | Doors, Windows & Architectural Hardware | $51.00–$90.99 | 6 | MPN: DDL242X-1HW-MB; Type: Smart deadbolt; GTIN: 0850071183160; Color: Matte Black; Material: Nickel; Style: Modern |
| Woodpeckers Baltic Birch Plywood | Lumber, Panels & Composites | $13.30–$423.12 | 5 | MPN: MF-PLY-12-12-18-P2; GTIN: 310836306109; Color: Natural; Size: Pack of 2 |
| Arizona Inventory Aluminum Composite Panel | Exterior Cladding & Facade Products | $105.00–$142.61 | 4 | — |
| Sika 515309 | Coatings, Sealants & Construction Adhesives | $10.64–$12.99 | 3 | MPN: 515309; Type: Construction Sealant; GTIN: 0033886093873; Color: White; Material: Polyurethane; Size: 1 Count (Pack Of 1) |
| LIQUID NAILS LN-903 | Coatings, Sealants & Construction Adhesives | $5.74–$6.12 | 2 | MPN: LN-903; GTIN: 0022078450037; Color: Tan; Material: Wood; Size: 10 Ounce; Style: Heavy Duty |
| PC Products 72561 | Coatings, Sealants & Construction Adhesives | $34.95–$38.69 | 2 | MPN: 72561; Type: Anchoring Epoxy System; GTIN: 0054983072561; Color: Gray; Style: BONDING_ADHESIVES |
| Aqara Smart Lock U100 | Doors, Windows & Architectural Hardware | $98.99–$119.99 | 2 | MPN: SDL-D01; Type: Keyless Lock; GTIN: 0192784000922; Color: Black; Material: Zinc; Style: Contemporary |
| ARPHA D180-A | Doors, Windows & Architectural Hardware | $31.64–$39.99 | 2 | MPN: D180-A; Type: Deadbolt / Keypad; Color: Black; Material: zinc; Style: Modern |
| Latch C2-EB1-IB1 | Doors, Windows & Architectural Hardware | $39.99–$47.00 | 2 | MPN: C2-EB1-IB1; Type: Deadbolt; Color: Black; Material: Aluminum / Bronze; Style: Modern |
| Philips Home Access 4000 Series | Doors, Windows & Architectural Hardware | $21.86–$49.86 | 2 | MPN: DDL240X-1HB; Type: Deadbolt; Color: Black; Style: Modern |

## Top Buying Guides by Search Demand (`buying_guides.json`)

| Buying Guide | Category | Monthly Search Demand | Active Offers |
| :--- | :--- | ---: | ---: |
| [Modular Home](https://structureandsurface.com/en/guides/prefab-modular-buildings/modular-home) | Prefab & Modular Buildings | 266,290 | 1 |
| [Mobile Home](https://structureandsurface.com/en/guides/prefab-modular-buildings/mobile-home) | Prefab & Modular Buildings | 193,170 | 0 |
| [Kitchen Faucet](https://structureandsurface.com/en/guides/plumbing-fixtures-sanitary-ware/kitchen-faucet) | Plumbing Fixtures & Sanitary Ware | 177,750 | 52 |
| [Trailer Home](https://structureandsurface.com/en/guides/prefab-modular-buildings/trailer-home) | Prefab & Modular Buildings | 167,590 | 1 |
| [Toilet Seat](https://structureandsurface.com/en/guides/plumbing-fixtures-sanitary-ware/toilet-seat) | Plumbing Fixtures & Sanitary Ware | 95,530 | 2 |
| [Barn Door](https://structureandsurface.com/en/guides/doors-windows-architectural-hardware/barn-door) | Doors, Windows & Architectural Hardware | 89,000 | 31 |
| [Spray Foam Insulation](https://structureandsurface.com/en/guides/insulation-drywall-ceiling-systems/spray-foam-insulation) | Insulation, Drywall & Ceiling Systems | 87,110 | 7 |
| [Manufactured Home](https://structureandsurface.com/en/guides/prefab-modular-buildings/manufactured-home) | Prefab & Modular Buildings | 78,240 | 0 |
| [Door Lock](https://structureandsurface.com/en/guides/doors-windows-architectural-hardware/door-lock) | Doors, Windows & Architectural Hardware | 63,570 | 46 |
| [Gorilla Adhesive](https://structureandsurface.com/en/guides/coatings-sealants-construction-adhesives/gorilla-adhesive) | Coatings, Sealants & Construction Adhesives | 60,500 | 2 |

## Files & Schema

### `products.csv`
Tabular benchmark of verified product entities (`178` rows):
- `entity_key`, `brand`, `model`, `canonical_name`: normalized product identity
- `category_key`, `category_name`: authoritative leaf category
- `offer_count`, `min_price_usd`, `median_price_usd`, `max_price_usd`, `currency`: real observed market offer statistics (empty when no active USD offer was recorded)
- `key_specs`: semicolon-delimited extracted technical specifications
- `guide_url`: live canonical reference page on `structureandsurface.com`
- `updated_at`: last verification date (`YYYY-MM-DD`)

### `buying_guides.json`
Structured JSON catalog containing category taxonomy summaries plus `250` live buying guides with `title`, `head_phrase`, `monthly_search_demand`, `intro`, `price_range`, `buying_tips`, `faq` (question/answer pairs), and live canonical `url`.

## Quick Start (Python)

```python
import json, pandas as pd

products = pd.read_csv("products.csv")
with open("buying_guides.json", encoding="utf-8") as f:
    guides = json.load(f)

print(f"Loaded {len(products)} products and {len(guides['guides'])} buying guides.")
```

## Attribution & License

Released under **CC-BY-4.0**. If you use this dataset in research, RAG benchmarks, or price-intelligence tooling, please attribute [Structure & Surface](https://structureandsurface.com/en).
