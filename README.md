## Q1 2027 Release (`2027-q1/`)

- **Archival Zenodo DOI**: [https://doi.org/10.5281/zenodo.25659137](https://doi.org/10.5281/zenodo.25659137) ([Zenodo Record](https://zenodo.org/records/25659137))
- **Hugging Face Dataset**: [gamny/esimtao-global-travel-esim-pricing-benchmark-2027-q1](https://huggingface.co/datasets/gamny/esimtao-global-travel-esim-pricing-benchmark-2027-q1)
- **Observation Window**: `2026-12-10` to `2026-12-23` | **Scope**: 30,640 partner-feed verified travel eSIM plans across 19 direct carrier feeds and 176 verified destinations (4 standardized buyer baskets across all 176 destinations = 704 scenario rows; 19-feed FUP/hotspot/Zero-eKYC audit; regional medians & Top 15 30-day+ digital nomad value ranking)
- **Live Open Data Hub**: [https://esimtao.com/data](https://esimtao.com/data) | **License**: CC BY 4.0
- See [`2027-q1/README.md`](./2027-q1/README.md) for the full Q1 2027 codebook, methodology, and BibTeX citation.

---

---
license: cc-by-4.0
pretty_name: Global Prepaid Travel eSIM Pricing, FUP & Hotspot Benchmark 2026
language:
- en
tags:
- travel
- esim
- roaming
- telecom
- pricing-benchmark
- fup
- structured-reference
size_categories:
- 10K<n<100K
---

# Global Prepaid Travel eSIM Pricing, FUP & Hotspot Benchmark 2026

**License**: Creative Commons Attribution 4.0 International (CC BY 4.0)  
**Maintainer**: [EsimTao](https://esimtao.com/) Research Desk (`admin@esimtao.com`)  
**Zenodo DOI**: [10.5281/zenodo.24834504](https://zenodo.org/records/24834504)  
**Latest Live Index Release**: `2026-12-19` (**13,506** verified live feed plans across **176** destinations & **12** direct partner feeds; full catalog tracks **17,143** plans across **239** destinations)

## Release Files

| File | Snapshot Date | Description |
| :--- | :--- | :--- |
| `price-index-2026-12-19.csv` | 2026-12-19 | Destination-level CC-BY 4.0 price index (176 destinations): plan count, provider count, floor/median $/GB (with anti-gaming `usableGb = min(dataGb, 2 * days)`), FUP disclosure %, and hotspot support %. |
| `price-index-2026-12-19.json` | 2026-12-19 | Full structured JSON price index with global summary metrics and per-destination distributions. |
| `freshness-2026-12-19.json` | 2026-12-19 | Per-provider sync timestamps, plan counts, and Fair Usage Policy (FUP) transparency telemetry. |
| `data.csv` | 2026-12-04 | Reproducible v1.0 plan-level baseline snapshot (6,690 normalized plans across 251 destinations and 6 providers). |

## Key 2026-12-19 Live Index Findings

- **Verified Feed Pool**: **13,506** plans (7,634 fixed-data + 5,872 unlimited-tier) across **12** live feeds.
- **Global Per-GB Pricing**: Floor **$0.32/GB**, Median **$2.26/GB**, P90 **$6.84/GB**.
- **FUP & Throttling Transparency**: **90.5%** (12,223 plans) explicitly disclose speed/daily-cap terms; **1,283** unlimited plans omit daily throttle caps and are transparently flagged as `Unverified`.
- **Hotspot / Tethering**: Supported on **99.6%** of verified plans.
- **Japan Benchmark**: 379 verified plans across 11 providers (min $1.19, floor $0.53/GB, median $1.99/GB).

## Live API, MCP & Reference Links

All endpoints below are public, read-only, and require no API key:

- Open Data Hub (JSON / CSV / Dataset Schema): https://esimtao.com/data
- Live Price Index (JSON): https://esimtao.com/data/price-index.json
- Live Price Index (CSV): https://esimtao.com/data/price-index.csv
- Live Feed Freshness: https://esimtao.com/data/freshness.json
- 13-Language FUP & Hotspot Matrix: https://esimtao.com/guides/esim-hotspot-and-fup-matrix
- Keyless Read-Only MCP Endpoint (Streamable HTTP JSON-RPC 2.0): https://esimtao.com/api/mcp
- OpenAPI 3.1.0 Spec: https://esimtao.com/openapi.json
- Pure Markdown Mirror Example: https://esimtao.com/md/esim/japan
- Live Destination & Deals Reference on [EsimTao](https://esimtao.com/):
  - https://esimtao.com/esim/japan
  - https://esimtao.com/deals
  - https://esimtao.com/calculator
  - https://esimtao.com/devices-supported

## Citation

> EsimTao Research Desk (2026). *Global Prepaid Travel eSIM Pricing, FUP & Hotspot Benchmark 2026* (v2.0, 2026-12-19). CC BY 4.0. https://esimtao.com/data | DOI: https://doi.org/10.5281/zenodo.24834504
