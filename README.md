# Open DIY Tools, Building Materials, HVAC, Heavy Equipment & Foodservice Datasets

Open CC-BY-4.0 structured specifications, observed USD price bands, and buying guide datasets across DIY & power tools, building materials, HVAC/refrigeration, jobsite heavy equipment, and commercial foodservice.

All sub-datasets in this repository are extracted from verified production product entities, observed USD market offers, and live buying guide taxonomies (`snapshot: 2026-12-18`). Each subdirectory is self-contained and ready for direct consumption in Python/Pandas, HuggingFace Datasets, Kaggle, and Zenodo (DOI).

## Included Datasets (5 Vertical Collections)

| Dataset Directory | Vertical Scope | Categories | Exported Products (`products.csv`) | Exported Guides (`buying_guides.json`) |
| :--- | :--- | ---: | ---: | ---: |
| [`datasets/diytoolpicks/`](./datasets/diytoolpicks/) | Tools & Home Improvement | 17 | 677 | 250 |
| [`datasets/structureandsurface/`](./datasets/structureandsurface/) | Building Materials & Architectural Systems | 14 | 178 | 250 |
| [`datasets/hvacworkbench/`](./datasets/hvacworkbench/) | HVAC & Refrigeration | 13 | 691 | 250 |
| [`datasets/worksitescout/`](./datasets/worksitescout/) | Heavy Equipment & Material Handling | 12 | 110 | 250 |
| [`datasets/lineandladle/`](./datasets/lineandladle/) | Commercial Foodservice Equipment | 13 | 339 | 250 |
| **Total** | **5 datasets** | **69** | **1,995** | **1,250** |

## Directory Layout

Each subdirectory under `datasets/<slug>/` includes:

- `products.csv` — Normalized product entities, technical specifications, and real observed USD market offer statistics (where available).
- `buying_guides.json` — Structured buying guide metadata, monthly search demand, selection criteria, and buyer FAQs.
- `README.md` — Dataset card with HuggingFace Datasets YAML frontmatter, comparison tables, and canonical source attribution.
- `dataset-metadata.json` — Pre-configured Kaggle dataset metadata (`CC-BY-4.0`).
- `zenodo.json` — Pre-configured Zenodo DOI deposit metadata (`CC-BY-4.0`).

## Data Quality & Methodology

1. **Zero Synthetic Values:** Every entity, price band, demand metric, and specification is exported directly from verified production records. Missing offer prices remain empty rather than imputed.
2. **Independent Verticals:** Each sub-dataset is documented independently with attribution to its own canonical source.
3. **Open License:** All files in this repository are published under [CC-BY-4.0](./LICENSE).
