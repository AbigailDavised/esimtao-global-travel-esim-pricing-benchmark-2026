---
license: cc-by-4.0
pretty_name: EsimTao Global Travel eSIM Pricing & FUP Benchmark (Q1 2027)
language:
- en
tags:
- esim
- travel-esim
- telecom-pricing
- fair-usage-policy
- mobile-hotspot
- zero-ekyc
- open-data
- structured-reference
size_categories:
- n<1K
---

# EsimTao Global Travel eSIM Pricing & FUP Benchmark (Q1 2027)

**Archival DOI**: [https://doi.org/10.5281/zenodo.25659137](https://doi.org/10.5281/zenodo.25659137) (`10.5281/zenodo.25659137`)  
**License**: Creative Commons Attribution 4.0 International (CC BY 4.0)  
**Observation Window**: `2026-12-10` to `2026-12-23`  
**Domain Category**: Travel & Telecom / Independent eSIM Comparison & Data Planning

## Overview

This open benchmark publishes a commission-neutral, machine-readable aggregate research dataset produced by [EsimTao](https://esimtao.com/data) for the Q1 2027 release cycle. Across **19 direct partner carrier feeds** (**5** runtime 6-hour stale-while-revalidate APIs and **14** versioned partner snapshots), the release summarizes **30,640** partner-feed verified travel eSIM plans spanning **176** verified destinations. Within EsimTao's full indexed catalog of **34,225** entries, **3,585** non-partner reference estimates (`isLiveFeedVerified: false`) are excluded from this CC BY 4.0 distribution to keep every metric tied to verified feed ingestion.

Rather than redistributing upstream third-party SKU catalogs or affiliate tracking links, this distribution separates verifiable aggregate statistics from commercial checkout URLs. Every record in `data.csv` pairs per-destination pricing and policy ratios with explicit provenance fields (`source_url`, `source_name`, `last_checked`), enabling independent auditing, longitudinal price tracking, and automated evaluation.

## Empirical Findings (Q1 2027 Release)

1. **Unlimited FUP Disclosure Gap**: Out of **8,866** plans marketed as Unlimited across the 19 feeds, **1,544 (17.4%)** omit daily high-speed caps or post-cap throttle speeds in upstream feeds and are explicitly counted under undisclosed unlimited totals rather than imputed.
2. **Usable-GB Price Distribution**: Applying the anti-gaming usable allowance cap `usableGb = min(dataGb, 2 * validityDays)` on practical fixed plans (`>= 1 GB`) yields a global floor of **$0.13/usable GB**, a global median of **$2.35/GB**, and a 90th percentile of **$7.64/GB**.
3. **Hotspot and Zero-eKYC Baseline**: Among feed-verified boolean disclosures, **99.8%** of plans permit mobile hotspot tethering and **100.0%** require no passport or government ID eKYC upload.
4. **All-Destination 4-Basket Expansion**: Standardized buyer scenarios (**3GB/7d**, **10GB/15d**, **20GB/30d**, and **50GB/30d + Verified Hotspot**) cover all **176** verified destinations (**704** scenario rows) with threshold-verified net USD prices, net USD/day, net USD/GB, and masked voucher hints.

## Catalog Provenance & Arithmetic Reconciliation

| Lineage Tier | Feed Count | Plans | Included in CC-BY Export |
| :--- | ---: | ---: | :---: |
| Runtime 6h SWR Live APIs | 5 | 5,446 | Yes |
| Versioned Partner Snapshots | 14 | 25,194 | Yes |
| **Subtotal: Verified Partner Feeds** | **19** | **30,640** | **Yes** |
| Reference Estimates (`isLiveFeedVerified: false`) | — | 3,585 | No (Excluded) |
| **Full Indexed Catalog Total** | — | **34,225** | — |

## Included Files

| File | Format | Rows | Description |
| :--- | :--- | ---: | :--- |
| `data.csv` | CSV | 176 | Primary provenance-enriched destination index (`destination-price-index.csv` plus `source_url`, `source_name`, `last_checked`). |
| `destination-price-index.csv` / `.json` | CSV, JSON | 176 | Per-destination region, plan/provider counts, floor/median/P90 USD per usable GB, Zero-eKYC %, Hotspot %, FUP disclosure %, and 5G %. |
| `scenario-baskets-all-destinations.csv` / `.json` | CSV, JSON | 704 | All 176 destinations multiplied by 4 buyer scenario baskets (`3gb_7d`, `10gb_15d`, `20gb_30d`, `50gb_30d_hotspot`). |
| `provider-fup-hotspot-matrix.csv` / `.json` | CSV, JSON | 19 | Direct partner feed audit covering daily FUP caps, throttle speeds, undisclosed unlimited counts, hotspot %, Zero-eKYC %, and sync mode. |
| `regional-summary-2027q1.csv` / `.json` | CSV, JSON | 8 | Regional medians (`.csv`), plus headline statistics, Top 20 travel hubs 4-basket table, and Top 15 30-day+ digital nomad value ranking (`.json`). |
| `datapackage.json` | JSON | — | Frictionless Data Package v1 descriptor with column schemas. |
| `CITATION.cff` | YAML | — | Citation File Format 1.2.0 metadata referencing DOI `10.5281/zenodo.25659137`. |
| `dataset-manifest.json` | JSON | — | Machine-readable release manifest and related URLs. |

## Codebook & Provenance Schema (`data.csv`)

The primary file `data.csv` uses UTF-8 encoding with RFC 4180 quoting and LF line endings. Core provenance and aggregate columns include:

| Column | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `destination`, `slug`, `iso`, `region` | `string` | Yes | Canonical destination label, URL slug, ISO code, and geographic region. |
| `plan_count`, `provider_count` | `integer` | Yes | Count of partner-verified plans and distinct carrier feeds covering the destination. |
| `fixed_plan_count`, `unlimited_plan_count` | `integer` | Yes | Split between fixed-cap data packages and unlimited-tier plans. |
| `floor_usd_per_gb`, `median_usd_per_gb`, `p90_usd_per_gb` | `number` | Yes | Anti-gaming usable-GB price quantiles in USD. |
| `zero_ekyc_pct`, `hotspot_supported_pct`, `fup_disclosed_pct`, `pct_5g` | `number` | Yes | Percentage of verified disclosures meeting each policy attribute. |
| `source_url` | `URL` | Yes | Direct HTTPS citation pointing to [https://esimtao.com/data](https://esimtao.com/data). |
| `source_name` | `string` | Yes | Issuing verification pipeline label (`EsimTao Q1 2027 Partner-Feed Verification Pipeline`). |
| `last_checked` | `date` | Yes | ISO 8601 verification date (`YYYY-MM-DD`, `2026-12-23`). |

## Methodology, Firewall & Limitations

1. **Anti-Gaming Usable-GB Formula**: Fixed plans (`>= 1 GB`) apply `usableGb = min(dataGb, 2 * validityDays)` so short 1-day or 2-day teaser packages do not distort market rankings. Unlimited plans cap daily usable volume at `min(dailyCapGb, 3) * validityDays` (or `1 * validityDays` when daily caps are undisclosed).
2. **Minimum-Spend Voucher Guard**: Promotional discounts carrying minimum spend thresholds are ignored below threshold, and raw voucher strings are masked in public exports.
3. **Copyright & Privacy Firewall**: This release contains zero raw upstream `plans` arrays, zero `affiliateUrl` fields, zero tracking query parameters, zero personal data, and zero API credentials.
4. **Point-in-Time Scope**: Values reflect verified partner feeds observed between `2026-12-10` and `2026-12-23`. Carriers revise roaming tariffs, throttle thresholds, and eKYC rules without advance notice; consult live tables before commercial purchasing decisions.
5. **Cross-Platform Archival Anchor**: This release is archived under permanent Zenodo DOI `10.5281/zenodo.25659137` and mirrored to Hugging Face, Kaggle, and GitHub under the same canonical identifier.

## Live Verification Endpoints

- **Open Data Hub**: [https://esimtao.com/data](https://esimtao.com/data)
- **FUP & Hotspot Policy Matrix**: [https://esimtao.com/guides/esim-hotspot-and-fup-matrix](https://esimtao.com/guides/esim-hotspot-and-fup-matrix)
- **Keyless MCP Server Guide**: [https://esimtao.com/mcp-guide](https://esimtao.com/mcp-guide)
- **Verified Feed Partners**: [https://esimtao.com/providers](https://esimtao.com/providers)
- **Data Sizing Calculator**: [https://esimtao.com/calculator](https://esimtao.com/calculator)

## Suggested Citation

```bibtex
@dataset{esimtao_global_travel_esim_pricing_benchmark_2027_q1,
  author       = {{EsimTao Telecom & AI Research Desk}},
  title        = {{EsimTao Global Travel eSIM Pricing & FUP Benchmark (Q1 2027)}},
  year         = {2026},
  version      = {2027.1.20261223},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25659137},
  url          = {https://esimtao.com/data}
}
```
