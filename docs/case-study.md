# Engineering case study | Soko Live

## Problem

Economic indicators, hazard bulletins and forecasts are published independently with different update intervals and geographic precision. A consolidated interface must preserve these distinctions.

## Engineering approach

The documented application combines World Bank inflation indicators, GDACS hazard alerts and Open-Meteo rainfall forecasts. The web interface presents source context and allows geographic information to be explored. The implementation details remain private.

```mermaid
flowchart LR
  A[Public data providers] --> B[Data integration]
  B --> C[Validation and provenance]
  C --> D[Geographic interface]
  D --> E[User interpretation]
```

*High-level conceptual workflow, not the private implementation architecture.*

## Business relevance

Relevant engineering skills include geospatial intelligence, operational reporting, data integration and public-information dashboards. These are transferable capabilities, not a claim that the project is deployed in any particular company.

## Technical stack

Next.js · JavaScript · REST APIs · Leaflet

## Limitations and readiness

Data is cached, and providers have different publication schedules. Map locations reflect source precision. Soko Live is not a real-time emergency warning service. No verified commercial outcomes are claimed.

## Evaluation and confidentiality

The public website demonstrates information filtering with fictional records. It does not reproduce the original data ingestion engine or live map. The original repository remains private. No customer data, internal configuration, source code or proprietary algorithms are included here.

[Request a supervised walkthrough](mailto:cyrilarthur0@gmail.com).

## v2.0 engineering milestone — 5 December 2026

The private development branch introduces statistical intelligence, country comparisons, provider diagnostics, temporal filtering, defensive rendering and structured reporting.

| Area | Evidence |
|---|---|
| Data quality | Required fields, geographic completeness, duplicate identifiers and source-reference validation |
| Statistics | Category distributions, freshness classes, country coverage and same-year inflation comparisons |
| Operations | Provider request outcomes, partial failure and record-count reconciliation |
| Reporting | Versioned JSON API and reproducible CSV/JSON exports |
| Security | Defensive rendering, source-link validation and spreadsheet formula-injection mitigation |

The matching CI run succeeded. The project's engineering record documents 63 passing regression tests, successful compilation, and a browser CSV/JSON consistency check using a real public-data snapshot on 5 December. That snapshot contained 12 observations and 7 of 8 country observations (87.5% coverage); these are historical validation results, not current operating metrics.

Country averages are unweighted comparisons, not official regional inflation estimates. Structural validation does not establish factual accuracy. Missing hazard records do not establish safety. The v2.0 feature branch and protected preview are not a claim of a merged production release. Full browser compatibility, accessibility and independent security evaluation remain outside the verified scope.

