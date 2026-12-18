---
license: cc-by-4.0
language:
- en
task_categories:
- tabular-classification
- question-answering
pretty_name: "HVAC Workbench — HVAC & Refrigeration Product Specs & Buying Guides Dataset"
tags:
- open-data
- product-specifications
- buying-guides
- price-benchmarks
- hvac-refrigeration
- hvacworkbench
configs:
- config_name: products
  data_files:
  - split: train
    path: products.csv
---

# HVAC Workbench — HVAC & Refrigeration Open Specs & Buying Guides Dataset

Structured open dataset of verified product entities, observed USD market price bands, technical attributes, and buyer-intent Q&A guides for **HVAC & Refrigeration**, curated from [HVAC Workbench](https://hvacworkbench.com/en).

- **Canonical Source:** [hvacworkbench.com](https://hvacworkbench.com/en)
- **Live Buying Guides Hub:** [https://hvacworkbench.com/en/guides](https://hvacworkbench.com/en/guides)
- **Live Reviews Index:** [https://hvacworkbench.com/en/reviews](https://hvacworkbench.com/en/reviews)
- **License:** Creative Commons Attribution 4.0 International (`CC-BY-4.0`)
- **Snapshot Date:** `2026-12-18`

## Dataset Summary

| Metric | Value |
| :--- | ---: |
| Vertical Domain | HVAC & Refrigeration |
| Active Taxonomy Categories | 13 |
| Product Entities Exported (`products.csv`) | 691 (of 691 active in source) |
| Buying Guides Exported (`buying_guides.json`) | 250 (of 1,712 live in source) |
| Observed Median Price Span | $7.95 – $45,450.00 USD (median $274.00) |

## Category Coverage

| Category | Live Buying Guides | Active Product Entities |
| :--- | ---: | ---: |
| [Water Heaters & Hydronic Equipment](https://hvacworkbench.com/en/guides/water-heaters-hydronic-equipment) | 489 | 168 |
| [Air Conditioners & Heat Pumps](https://hvacworkbench.com/en/guides/air-conditioners-heat-pumps) | 301 | 125 |
| [Furnaces, Boilers & Heating Systems](https://hvacworkbench.com/en/guides/furnaces-boilers-heating-systems) | 218 | 28 |
| [Fans, Blowers & Air Movement](https://hvacworkbench.com/en/guides/hvac-fans-blowers-air-movement) | 114 | 30 |
| [HVAC Replacement Parts](https://hvacworkbench.com/en/guides/hvac-replacement-parts) | 109 | 62 |
| [Ventilation, Ducting & Air Distribution](https://hvacworkbench.com/en/guides/ventilation-ducting-air-distribution) | 85 | 23 |
| [Thermostats & HVAC Controls](https://hvacworkbench.com/en/guides/thermostats-hvac-controls) | 69 | 66 |
| [Refrigeration Valves, Pumps & Line Components](https://hvacworkbench.com/en/guides/refrigeration-valves-pumps-line-components) | 61 | 45 |
| [Compressors](https://hvacworkbench.com/en/guides/hvac-refrigeration-compressors) | 58 | 31 |
| [HVAC Service Tools & Instruments](https://hvacworkbench.com/en/guides/hvac-service-tools) | 56 | 32 |
| [Air Filtration & Indoor Air Quality](https://hvacworkbench.com/en/guides/air-filtration-indoor-air-quality) | 53 | 23 |
| [Condensers, Evaporators & Coils](https://hvacworkbench.com/en/guides/condensers-evaporators-coils) | 53 | 13 |

## Sample Benchmarked Products (`products.csv`)

| Product | Category | Observed Price Band (USD) | Active Offers | Key Specifications |
| :--- | :--- | :---: | ---: | :--- |
| Honeywell TH1110D2009 | Thermostats & HVAC Controls | $25.75–$388.89 | 9 | MPN: TH1110D2009; Color: White; Battery Size: AA; Compatible Brand: Honeywell; Compatible Product: Central Air Conditioner / Furnace / Heat Pump (1 Heat/1 Cool) / HVAC; Control St… |
| Rinnai RX199IN | Water Heaters & Hydronic Equipment | $949.99–$1,532.79 | 8 | MPN: RX199IN; Type: Tankless Water Heater / Boiler; Color: Gray; BTU/h Heating Rating: 199, 000; Country/Region of Manufacture: Japan; EC Range: A - G |
| Rheem Performance | Water Heaters & Hydronic Equipment | $200.00–$1,248.15 | 6 | MPN: XG40T06EC36U1; Type: Tankless Water Heater / Boiler; Color: Gray; Amperage: 0.3 A; Arham: 902; Asma: 5402 |
| MIZUDO Tankless Water Heater | Water Heaters & Hydronic Equipment | $179.99–$349.99 | 5 | MPN: Instant Hot Tankless Water; Type: Tankless Water Heater / Boiler; Color: White; Amperage: 46 A; BTU/h Heating Rating: 120, 000BTU; Country/Region of Manufacture: China |
| Rheem Retex-27 | Water Heaters & Hydronic Equipment | $175.00–$400.00 | 5 | MPN: RETEX27; Type: Tankless Water Heater; Color: Gray; Country/Region of Manufacture: United States; Energy Star: A; Features: Variable Temperature / Digital Display / Digital |
| Hisense AP0525CR1W | Air Conditioners & Heat Pumps | $169.00–$179.00 | 4 | MPN: ‎AP0522CR1W; Color: White; Area Covered: 150 sq ft.; BTU Cooling Rating: 5000-5999 BTU; Compressor Type: Remote; Control Style: Remote Control |
| Honeywell T4 Pro | Thermostats & HVAC Controls | $34.10–$49.99 | 4 | MPN: TH4110U2005/U; Color: White; Battery Size: AA; Compatible Brand: Honeywell; Compatible Model: TH4110U2005; Compatible Product: Heat Pump / Central Heat |
| Rinnai V53DeP | Water Heaters & Hydronic Equipment | $467.49–$549.99 | 4 | MPN: V53DEP; Type: Tankless Water Heater / Boiler; Amperage: 120 A; BTU/h Heating Rating: 120, 000; Country/Region of Manufacture: Japan; Features: Outdoor |
| Commercial Electric HTSA15CWB | Thermostats & HVAC Controls | $22.00–$39.99 | 4 | MPN: HTSA15CWB; Type: Fans; GTIN: 192968025864; Color: White; Material: Plastic |
| Hisense AP0625CR1W | Air Conditioners & Heat Pumps | $189.00–$209.00 | 3 | MPN: AP0625CR1W; Type: Portable Air Conditioner; Color: White; Area Covered: 250 sq ft; BTU Cooling Rating: 6000 BTU; Control Style: Remote Control / Push Button |

## Top Buying Guides by Search Demand (`buying_guides.json`)

| Buying Guide | Category | Monthly Search Demand | Active Offers |
| :--- | :--- | ---: | ---: |
| [Tankless Water Heater](https://hvacworkbench.com/en/guides/water-heaters-hydronic-equipment/tankless-water-heater) | Water Heaters & Hydronic Equipment | 448,710 | 157 |
| [Instant Water Heater](https://hvacworkbench.com/en/guides/water-heaters-hydronic-equipment/instant-water-heater) | Water Heaters & Hydronic Equipment | 242,580 | 39 |
| [Water Heater](https://hvacworkbench.com/en/guides/water-heaters-hydronic-equipment/water-heater) | Water Heaters & Hydronic Equipment | 228,470 | 301 |
| [Tankless Hot Water Tank](https://hvacworkbench.com/en/guides/water-heaters-hydronic-equipment/tankless-hot-water-tank) | Water Heaters & Hydronic Equipment | 205,400 | 27 |
| [Tankless Instant Water Heater](https://hvacworkbench.com/en/guides/water-heaters-hydronic-equipment/tankless-instant-water-heater) | Water Heaters & Hydronic Equipment | 201,000 | 28 |
| [Continuous Water Heater](https://hvacworkbench.com/en/guides/water-heaters-hydronic-equipment/continuous-water-heater) | Water Heaters & Hydronic Equipment | 201,000 | 2 |
| [Instantaneous Water Heater](https://hvacworkbench.com/en/guides/water-heaters-hydronic-equipment/instantaneous-water-heater) | Water Heaters & Hydronic Equipment | 201,000 | 1 |
| [Waterless Tank Heater](https://hvacworkbench.com/en/guides/water-heaters-hydronic-equipment/waterless-tank-heater) | Water Heaters & Hydronic Equipment | 201,000 | 0 |
| [Portable Air Conditioner](https://hvacworkbench.com/en/guides/air-conditioners-heat-pumps/portable-air-conditioner) | Air Conditioners & Heat Pumps | 200,620 | 205 |
| [Air Purifier](https://hvacworkbench.com/en/guides/air-filtration-indoor-air-quality/air-purifier) | Air Filtration & Indoor Air Quality | 131,050 | 12 |

## Files & Schema

### `products.csv`
Tabular benchmark of verified product entities (`691` rows):
- `entity_key`, `brand`, `model`, `canonical_name`: normalized product identity
- `category_key`, `category_name`: authoritative leaf category
- `offer_count`, `min_price_usd`, `median_price_usd`, `max_price_usd`, `currency`: real observed market offer statistics (empty when no active USD offer was recorded)
- `key_specs`: semicolon-delimited extracted technical specifications
- `guide_url`: live canonical reference page on `hvacworkbench.com`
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

Released under **CC-BY-4.0**. If you use this dataset in research, RAG benchmarks, or price-intelligence tooling, please attribute [HVAC Workbench](https://hvacworkbench.com/en).
