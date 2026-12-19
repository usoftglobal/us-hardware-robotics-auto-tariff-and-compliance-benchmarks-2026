---
license: cc-by-4.0
language:
- en
task_categories:
- tabular-classification
- tabular-regression
pretty_name: "Robotics, Home Energy Storage, Automotive WMI, US Logistics, Compliance & AI Specs Benchmarks (2026–2027)"
tags:
- open-data
- robotics
- energy-storage
- automotive-vin
- freight-logistics
- us-compliance
- llm-specs
configs:
- config_name: vinspecscheck
  data_files:
  - split: train
    path: benchmarks/vinspecscheck/wmi_makes.csv
- config_name: htstariff
  data_files:
  - split: train
    path: benchmarks/htstariff/nmfc_freight_classes.csv
- config_name: workdocgen
  data_files:
  - split: train
    path: benchmarks/workdocgen/us_51_state_compliance.csv
- config_name: robotpricechart
  data_files:
  - split: train
    path: benchmarks/robotpricechart/robots_specs_summary.csv
- config_name: gridandcell
  data_files:
  - split: train
    path: benchmarks/gridandcell/energy_storage_specs.csv
- config_name: topupchart
  data_files:
  - split: train
    path: benchmarks/topupchart/platforms_safety_summary.csv
- config_name: llmbucket
  data_files:
  - split: train
    path: benchmarks/llmbucket/llm_models_summary.csv
---

# Robotics, Home Energy Storage, Automotive WMI, US Logistics, Compliance & AI Specs Benchmarks (2026–2027)

Open CC-BY-4.0 cross-industry reference benchmark dataset covering **automotive WMI & repair labor hours, NMFC freight density classes & 3PL fees, 51-jurisdiction US statutory LLC/lease/HR rules, consumer & humanoid robotics specs, home battery/balcony solar/V2H systems, UID-only digital top-up safety tiers, and frontier LLM model specifications** (`snapshot: 2026-12-19`).

## Included Open Reference Benchmarks (7 Sources)

| Canonical Source | Directory | Domain Scope | Verified Coverage |
| :--- | :--- | :--- | :--- |
| [VinSpecsCheck](https://vinspecscheck.com/) | [`benchmarks/vinspecscheck/`](./benchmarks/vinspecscheck/README.md) | Automotive WMI Prefixes & Repair Labor Benchmarks | 36 automaker WMI profiles + 22 repair labor/parts benchmarks |
| [HTSTariff](https://htstariff.com/) | [`benchmarks/htstariff/`](./benchmarks/htstariff/README.md) | US NMFC Freight Classes & 3PL Fulfillment Benchmarks | 18 NMFC freight density tiers + 6 3PL warehouse fee benchmarks |
| [WorkDocGen](https://workdocgen.com/) | [`benchmarks/workdocgen/`](./benchmarks/workdocgen/README.md) | US 51-Jurisdiction LLC, Lease & HR Statutory Rules | 51 US state statutory LLC, lease deposit & HR compliance profiles |
| [RobotPriceChart](https://robotpricechart.com/) | [`benchmarks/robotpricechart/`](./benchmarks/robotpricechart/README.md) | Consumer, Lawn & Humanoid Robotics Specs & Price Bands | 39 robotics models (specs, navigation, slope ratings & USD price bands) |
| [GridAndCell](https://gridandcell.com/) | [`benchmarks/gridandcell/`](./benchmarks/gridandcell/README.md) | Home Battery, Balcony Solar & V2H Storage Benchmarks | 20 home battery, balcony solar & V2H hardware profiles |
| [TopUpChart](https://topupchart.com/) | [`benchmarks/topupchart/`](./benchmarks/topupchart/README.md) | UID-Only Game Top-Up Safety & Currency Index | 16 top-up platform safety profiles + 45 game/gift-card currency definitions |
| [LLMBucket](https://llmbucket.com/) | [`benchmarks/llmbucket/`](./benchmarks/llmbucket/README.md) | Frontier LLM Specs, Context Windows & Reference API Rates | 34 frontier LLM model specifications & reference API token rates |

## Methodology & Data Integrity

1. **100% Real Verified Data:** Extracted directly from live production reference catalogs and public statutory/manufacturer specifications. Zero synthetic or fabricated values.
2. **Summary Benchmarks + Interactive Calculators:** Full real-time offer comparisons, interactive calculators, and scenario matchers live on each canonical source website listed above.
3. **License:** `CC-BY-4.0`. Cite the canonical source websites listed above when referencing these benchmarks.
