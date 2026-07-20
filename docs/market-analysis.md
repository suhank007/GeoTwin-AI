# Market Analysis

[← Back to README](../README.md)

> [!IMPORTANT]
> This document intentionally does **not** include invented TAM/SAM/SOM dollar figures. Credible market sizing requires primary research (analyst reports, customer interviews, industry data) that has not yet been conducted. Presenting fabricated numbers would be worse than presenting none — this section describes market **structure and dynamics** honestly, and flags exactly where quantitative sizing work is still needed.

## Table of Contents

- [Market Structure](#market-structure)
- [Entry Market: Manufacturing Data Quality & PLM Analytics](#entry-market-manufacturing-data-quality--plm-analytics)
- [Adjacent Markets: Future Modules](#adjacent-markets-future-modules)
- [Macro Trends Supporting the Opportunity](#macro-trends-supporting-the-opportunity)
- [What Still Needs to Be Validated](#what-still-needs-to-be-validated)
- [How Sizing Will Be Done Properly](#how-sizing-will-be-done-properly)

## Market Structure

GeoTwin AI sits at the intersection of several established software categories rather than inventing a new one from scratch:

```mermaid
graph TD
    subgraph Established_Categories["Established Software Categories"]
        PLM["PLM / Engineering Data Management<br/>(Dassault, Siemens, PTC)"]
        BI["Business Intelligence & Analytics<br/>(Power BI, Tableau)"]
        DP["Data Platforms<br/>(Databricks, Snowflake)"]
        DT["Digital Twin / Geospatial Visualization<br/>(Cesium-class tooling)"]
        AI["Enterprise AI Copilots<br/>(emerging category)"]
    end
    GeoTwin["GeoTwin AI"]
    PLM --> GeoTwin
    BI --> GeoTwin
    DP --> GeoTwin
    DT --> GeoTwin
    AI --> GeoTwin
```

The thesis is not "create a new market" — it's "combine capabilities from adjacent, well-funded categories into a workflow that currently requires stitching several tools together manually."

## Entry Market: Manufacturing Data Quality & PLM Analytics

The first module targets a specific, well-understood pain point inside a large, established category (PLM and engineering data management):

- **Who feels this pain:** engineering and manufacturing teams using PLM systems (e.g., Teamcenter, Windchill, ENOVIA-class tools) alongside ERP systems, where BOM inconsistency and duplicate part records are a known, recurring operational cost.
- **Why it's underserved today:** existing PLM/ERP vendors focus on system-of-record functionality, not proactive AI-driven data quality monitoring; existing BI tools require someone to already know what to look for.
- **Buyer profile (hypothesis, not validated):** engineering operations, data governance, or digital transformation leads inside mid-to-large manufacturing and aerospace/industrial organizations.

This hypothesis is informed by the founder's direct exposure to manufacturing, engineering data, and PLM environments (see [README — Founder](../README.md#founder)) — it is a starting hypothesis to be tested through customer discovery, not a validated market study.

## Adjacent Markets: Future Modules

| Future Module | Adjacent Market Category | Rationale for Sequencing After Manufacturing |
|---|---|---|
| **Climate Intelligence** | Environmental monitoring, ESG reporting, climate risk analytics | Requires different data sources (satellite, weather, emissions) and a distinct buyer (sustainability/ESG roles) — validated demand for the core AI-agent + digital-twin architecture should come first |
| **Mobility Intelligence** | Supply chain visibility, logistics analytics, fleet/traffic monitoring | Shares geospatial/real-time architecture with Manufacturing and Infrastructure modules, but a distinct buyer (logistics/ops) |
| **Infrastructure Intelligence** | Smart cities, utilities analytics, public infrastructure monitoring | Longest sales cycles (often public sector) — sequenced last deliberately |

## Macro Trends Supporting the Opportunity

These are directionally well-established, publicly observable trends — cited qualitatively rather than with unverified statistics:

- Enterprise software buyers increasingly expect **AI-assisted workflows** as a baseline feature, not a differentiator, which is both a tailwind (demand exists) and a competitive pressure (incumbents are adding AI features too — see [`docs/competitive-analysis.md`](competitive-analysis.md)).
- **Digital twin** adoption has moved from novelty to mainstream discussion in manufacturing, aerospace, and infrastructure sectors, driven by falling costs of real-time data infrastructure and 3D/geospatial rendering technology.
- **Cloud data platforms** (Azure, Databricks, Snowflake) are now the default enterprise choice, which lowers the integration barrier for a platform designed to sit on top of them rather than replace them.
- **Climate and ESG reporting requirements** are increasing globally, which is a plausible long-term tailwind for the Climate Intelligence module specifically — though this has not been validated against any specific regulatory timeline in this document.

## What Still Needs to Be Validated

In the interest of transparency, here is what this analysis does **not** yet know:

- The actual size (revenue potential) of the manufacturing data-quality niche, specifically.
- Willingness to pay — no pricing has been tested with any prospective customer.
- Whether the buyer persona hypothesis (engineering ops / data governance / digital transformation leads) is correct.
- Sales cycle length and procurement complexity in target segments (especially infrastructure/public sector).

## How Sizing Will Be Done Properly

Rather than fabricate numbers now, the plan is:

1. Conduct structured customer discovery interviews (see [`docs/roadmap.md`](roadmap.md), 2026 milestones) to validate the problem and buyer hypothesis.
2. Use recognized third-party market research (properly cited, not invented) once a specific, defensible market segment definition exists.
3. Build a bottom-up sizing model from real discovery data (number of target accounts × realistic price point × realistic penetration) rather than a top-down guess.

This section will be updated with real figures once that work is done — not before.

---

[← Back to README](../README.md) · [← Business Model](business-model.md) · [Next: Competitive Analysis →](competitive-analysis.md)
