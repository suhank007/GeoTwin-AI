# Pitch Deck (Markdown Edition)

[← Back to README](../README.md)

> [!NOTE]
> This is a text-first version of the pitch narrative, kept in the repository so it stays version-controlled and honest alongside the code. A slide-deck (PDF/Keynote) version may be produced separately for incubator applications and investor conversations — this document is the source of truth it would be built from.

## Table of Contents

1. [Cover](#1-cover)
2. [The Problem](#2-the-problem)
3. [The Solution](#3-the-solution)
4. [Product Modules](#4-product-modules)
5. [Why Now](#5-why-now)
6. [Market](#6-market)
7. [Business Model](#7-business-model)
8. [Competition](#8-competition)
9. [Traction](#9-traction)
10. [Roadmap](#10-roadmap)
11. [Team](#11-team)
12. [The Ask](#12-the-ask)

---

## 1. Cover

**GeoTwin AI**
*AI Decision Intelligence Platform*

Founder: Ankit Parihar · Bivonix ([bivonix.com](https://bivonix.com))
Stage: Early-stage prototype · Pre-seed, pre-revenue

---

## 2. The Problem

Organizations sit on more data than they can act on.

- Engineering and manufacturing data lives across disconnected PLM, ERP, and spreadsheet systems.
- Duplicate parts, inconsistent BOMs, and unvalidated records erode trust in the data — and in the systems built on top of it.
- Decision-makers spend disproportionate time **searching and validating** data instead of **acting** on it.
- Reporting is manual, backward-looking, and slow to reflect what's actually happening.

This isn't a lack of data. It's a lack of **trustworthy, actionable, real-time understanding** of the data that already exists.

## 3. The Solution

GeoTwin AI combines four capabilities into one platform:

```mermaid
mindmap
  root((GeoTwin AI))
    AI Agents
      Domain-aware copilots
      Natural language Q&A
    Knowledge Graphs
      Entity relationships
      Duplicate & anomaly detection
    Geospatial Intelligence
      Digital twin visualization
      Real-time spatial context
    Data Analytics
      Predictive insights
      Quality monitoring
```

The result: instead of querying a dashboard and hoping you asked the right question, you interact with a live model of your system — one that can flag problems on its own and explain them when asked.

## 4. Product Modules

GeoTwin AI is built as a modular platform, not a single-industry tool.

| # | Module | Status |
|---|---|---|
| 1 | **Manufacturing Intelligence** | First implementation — in active prototyping |
| 2 | **Climate Intelligence** | Planned |
| 3 | **Mobility Intelligence** | Planned |
| 4 | **Infrastructure Intelligence** | Planned |

Full detail on each module: [`modules/`](../modules/).

## 5. Why Now

- LLM-based reasoning over structured/domain data is finally reliable and affordable enough to build on.
- Enterprise appetite for "AI copilots" grounded in real internal data (not generic chat) is high and growing.
- Digital twin and geospatial visualization tooling (Cesium, deck.gl-class engines) has matured to the point a small team can build credible 3D/spatial experiences without a large graphics team.
- Cloud data platforms (Azure, Databricks) that GeoTwin AI is designed to sit on top of are already the default enterprise choice — reducing integration friction.

## 6. Market

See [`docs/market-analysis.md`](market-analysis.md) for the full breakdown. In summary: the entry point is manufacturing data quality and PLM/engineering analytics, a market defined by the size of global manufacturing and engineering software spend, with adjacent expansion into climate, mobility, and infrastructure intelligence as later modules mature.

> [!IMPORTANT]
> No market-sizing figures in this repository are original primary research. Where third-party estimates are referenced, they are described as such with the understanding they need independent verification before being used in any formal fundraising context.

## 7. Business Model

See [`docs/business-model.md`](business-model.md) for full detail. In summary: SaaS subscription and enterprise licensing as the core, supplemented by implementation services, AI consulting, premium AI modules, training, and enterprise support — with a marketplace as a future, not current, revenue line.

## 8. Competition

See [`docs/competitive-analysis.md`](competitive-analysis.md). GeoTwin AI does not claim to out-compete Microsoft, Palantir, Snowflake, Databricks, Dassault Systèmes, Siemens, or PTC on their core strengths. The differentiation is in combining domain-aware AI agents with geospatial digital twin visualization in a modular platform, positioned as complementary to (and often built on top of) this existing infrastructure rather than a wholesale replacement for it.

## 9. Traction

> [!IMPORTANT]
> **Honest status: none yet.** No customers, no revenue, no signed pilots, no funding, and no investors at this stage. This section exists so that traction can be reported truthfully as it is achieved — it is not being used to imply traction that doesn't exist.

## 10. Roadmap

See [`docs/roadmap.md`](roadmap.md) for the full year-by-year plan (2026 prototype and validation → 2027 pilot customers and commercial MVP → 2028 European expansion and platform maturity).

## 11. Team

**Ankit Parihar** — Founder.

- Graduate, Toulouse Business School (Grande École Program)
- Internship: Liebherr Aerospace
- Professional experience across Data Analytics, Business Intelligence, Digital Transformation, AI, Data Engineering, and Business Consulting
- Direct exposure to manufacturing, engineering data, and PLM environments
- Also founder of [Bivonix](https://bivonix.com), a data/AI consulting practice

Full detail: [README — Founder](../README.md#founder).

## 12. The Ask

At this stage, the ask is not capital — it's validation:

- **Design partners** willing to pressure-test the manufacturing data quality hypothesis against real (anonymized or synthetic-mirrored) engineering data.
- **Domain feedback** from people who have lived the BOM/PLM data-quality problem first-hand.
- **Incubator support** (see [`docs/singa-application.md`](singa-application.md)) for mentorship, structured customer discovery, and go-to-market guidance — not primarily for funding at this point.

A future round of fundraising, if pursued, is addressed separately in [`docs/funding-plan.md`](funding-plan.md) — and will not happen ahead of real validation.

---

[← Back to README](../README.md) · [← Vision](vision.md) · [Next: Business Model →](business-model.md)
