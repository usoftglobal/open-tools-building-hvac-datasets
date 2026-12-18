---
license: cc-by-4.0
language:
- en
task_categories:
- tabular-classification
- question-answering
pretty_name: "Worksite Scout — Heavy Equipment & Material Handling Product Specs & Buying Guides Dataset"
tags:
- open-data
- product-specifications
- buying-guides
- price-benchmarks
- heavy-equipment-material-handling
- worksitescout
configs:
- config_name: products
  data_files:
  - split: train
    path: products.csv
---

# Worksite Scout — Heavy Equipment & Material Handling Open Specs & Buying Guides Dataset

Structured open dataset of verified product entities, observed USD market price bands, technical attributes, and buyer-intent Q&A guides for **Heavy Equipment & Material Handling**, curated from [Worksite Scout](https://worksitescout.com/en).

- **Canonical Source:** [worksitescout.com](https://worksitescout.com/en)
- **Live Buying Guides Hub:** [https://worksitescout.com/en/guides](https://worksitescout.com/en/guides)
- **Live Reviews Index:** [https://worksitescout.com/en/reviews](https://worksitescout.com/en/reviews)
- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)
- **Snapshot Date:** `2026-12-18`

## Dataset Summary

| Metric | Value |
| :--- | ---: |
| Vertical Domain | Heavy Equipment & Material Handling |
| Active Taxonomy Categories | 12 |
| Product Entities Exported (`products.csv`) | 110 (of 110 active in source) |
| Buying Guides Exported (`buying_guides.json`) | 250 (of 1,091 live in source) |
| Observed Median Price Span | $10.00 – $9,900.00 USD (median $537.14) |

## Category Coverage

| Category | Live Buying Guides | Active Product Entities |
| :--- | ---: | ---: |
| [Concrete, Paving & Roadwork Equipment](https://worksitescout.com/en/guides/concrete-paving-roadwork-equipment) | 148 | 2 |
| [Loaders & Skid Steers](https://worksitescout.com/en/guides/loaders-skid-steers) | 133 | 4 |
| [Excavators & Backhoes](https://worksitescout.com/en/guides/excavators-backhoes) | 124 | 6 |
| [Dozers, Graders & Compaction](https://worksitescout.com/en/guides/dozers-graders-compaction) | 106 | 8 |
| [Cranes, Hoists & Aerial Lifts](https://worksitescout.com/en/guides/cranes-hoists-aerial-lifts) | 106 | 4 |
| [Attachments & Work Tools](https://worksitescout.com/en/guides/heavy-equipment-attachments-work-tools) | 98 | 12 |
| [Equipment Trailers & Specialized Site Transport](https://worksitescout.com/en/guides/equipment-trailers-site-transport) | 97 | 5 |
| [Forklifts & Telehandlers](https://worksitescout.com/en/guides/forklifts-telehandlers) | 93 | 0 |
| [Pallet Jacks, Stackers & Warehouse Vehicles](https://worksitescout.com/en/guides/pallet-jacks-stackers-warehouse-vehicles) | 83 | 7 |
| [Conveyors, Loading Docks & Racking](https://worksitescout.com/en/guides/conveyors-loading-docks-racking) | 59 | 20 |
| [Engines, Undercarriage & Replacement Parts](https://worksitescout.com/en/guides/heavy-equipment-engines-undercarriage-parts) | 24 | 42 |
| [Mining, Quarry & Aggregate Equipment](https://worksitescout.com/en/guides/mining-quarry-aggregate-equipment) | 20 | 0 |

## Sample Benchmarked Products (`products.csv`)

| Product | Category | Observed Price Band (USD) | Active Offers | Key Specifications |
| :--- | :--- | :---: | ---: | :--- |
| GARVEE Hydraulic Material Lift | Pallet Jacks, Stackers & Warehouse Vehicles | $192.07–$281.60 | 11 | Color: Orange; Material: Heavy-Duty Steel |
| TECHTONGDA Conveyor Machine | Conveyors, Loading Docks & Racking | $1,305.85–$2,689.05 | 3 | MPN: 11-230581; GTIN: 198462058179; Material: Stainless Steel+PVC |
| Garvee 7HP Plate Compactor Rammer | Dozers, Graders & Compaction | $570.99–$579.99 | 3 | Type: Plate Compactor; Color: Orange |
| Hozlyblogors Replace HD7070 | Concrete, Paving & Roadwork Equipment | $49.67–$49.67 | 2 | Type: Concrete Wet Screed Drive Axle; Color: Black (as pictures shown); Material: High quality and durable rubber |
| PentaLift 250-1313 | Conveyors, Loading Docks & Racking | $187.50–$187.50 | 2 | MPN: MFRSA32 |
| Uimoso VV-YSJ785CC | Dozers, Graders & Compaction | $361.99–$382.99 | 2 | MPN: RYPBYS22128HP0NRO; Type: Plate Compactor |
| MMS YMJ-CB-S-LZ | Attachments & Work Tools | $1,979.00–$1,980.00 | 2 | Compatible Equipment Type: Skid Steer Loader; Country/Region of Manufacture: China |
| MotoVertex Replace HD7070 | Concrete, Paving & Roadwork Equipment | $46.74–$46.74 | 1 | Type: Concrete Wet Screed Drive Axle; Color: Black (as pictures shown); Material: High quality and durable rubber |
| HYTROL 190E24EZ | Conveyors, Loading Docks & Racking | $599.00–$599.00 | 1 | MPN: 190E24EZ; Type: Conveyors |
| INTRALOX D4DGL1-3 | Conveyors, Loading Docks & Racking | $17.50–$17.50 | 1 | MPN: D4DGL1-3 |

## Top Buying Guides by Search Demand (`buying_guides.json`)

| Buying Guide | Category | Monthly Search Demand | Active Offers |
| :--- | :--- | ---: | ---: |
| [Skid Steer](https://worksitescout.com/en/guides/loaders-skid-steers/skid-steer) | Loaders & Skid Steers | 238,090 | 15 |
| [Pallet Jack](https://worksitescout.com/en/guides/pallet-jacks-stackers-warehouse-vehicles/pallet-jack) | Pallet Jacks, Stackers & Warehouse Vehicles | 85,230 | 14 |
| [Engine Hoist](https://worksitescout.com/en/guides/cranes-hoists-aerial-lifts/engine-hoist) | Cranes, Hoists & Aerial Lifts | 25,500 | 4 |
| [Motor Hoist](https://worksitescout.com/en/guides/cranes-hoists-aerial-lifts/motor-hoist) | Cranes, Hoists & Aerial Lifts | 24,200 | 0 |
| [Plate Compactor](https://worksitescout.com/en/guides/dozers-graders-compaction/plate-compactor) | Dozers, Graders & Compaction | 22,520 | 13 |
| [Forklift](https://worksitescout.com/en/guides/forklifts-telehandlers/forklift) | Forklifts & Telehandlers | 20,410 | 1 |
| [Loading Dock](https://worksitescout.com/en/guides/conveyors-loading-docks-racking/loading-dock) | Conveyors, Loading Docks & Racking | 18,150 | 0 |
| [Concrete Stepping Stone](https://worksitescout.com/en/guides/concrete-paving-roadwork-equipment/concrete-stepping-stone) | Concrete, Paving & Roadwork Equipment | 14,800 | 0 |
| [Cement Mixer](https://worksitescout.com/en/guides/concrete-paving-roadwork-equipment/cement-mixer) | Concrete, Paving & Roadwork Equipment | 14,120 | 0 |
| [Concrete Mixer](https://worksitescout.com/en/guides/concrete-paving-roadwork-equipment/concrete-mixer) | Concrete, Paving & Roadwork Equipment | 14,120 | 0 |

## Files & Schema

### `products.csv`
Tabular benchmark of verified product entities (`110` rows):
- `entity_key`, `brand`, `model`, `canonical_name`: normalized product identity
- `category_key`, `category_name`: authoritative leaf category
- `offer_count`, `min_price_usd`, `median_price_usd`, `max_price_usd`, `currency`: real observed market offer statistics (empty when no active USD offer was recorded)
- `key_specs`: semicolon-delimited extracted technical specifications
- `guide_url`: live canonical reference page on `worksitescout.com`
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

Released under **CC-BY-4.0**. If you use this dataset in research, RAG benchmarks, or price-intelligence tooling, please attribute [Worksite Scout](https://worksitescout.com/en).
