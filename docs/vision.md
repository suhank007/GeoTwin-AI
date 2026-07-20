# Vision

[← Back to README](../README.md)

> [!NOTE]
> GeoTwin AI is an early-stage, pre-product initiative. This document describes intent and direction, not delivered capability. See [Project Status](../README.md#project-status) for what exists today.

## Table of Contents

- [In One Sentence](#in-one-sentence)
- [Why This, Why Now](#why-this-why-now)
- [The Core Idea](#the-core-idea)
- [Design Principle: Modular, Not Monolithic](#design-principle-modular-not-monolithic)
- [What GeoTwin AI Is Not](#what-geotwin-ai-is-not)
- [Long-Term Direction](#long-term-direction)

## In One Sentence

GeoTwin AI is an AI-powered decision intelligence platform that turns complex enterprise and environmental data into actionable insight — starting with manufacturing data quality, and expanding module by module into climate, mobility, and infrastructure intelligence.

## Why This, Why Now

Three trends are converging in a way that makes this worth building now, rather than in the abstract:

1. **Enterprise data volume has outpaced human review capacity.** Engineering, manufacturing, and operational systems (PLM, ERP, MES) generate more records than any team can manually validate. Data quality problems compound silently until they surface as expensive downstream failures.
2. **Large language models make unstructured reasoning over structured data economically viable.** Tasks that used to require a dedicated data analyst — "find the duplicate parts," "explain why this record looks wrong," "summarize this quarter's anomalies" — can now be assisted by an AI agent grounded in the actual data, not a generic chatbot.
3. **Geospatial and real-time data are becoming default expectations, not premium add-ons.** Whether it's a factory floor, a supply chain, or a city, decision-makers increasingly expect to *see* their system as a live, spatial model — not read about it in a static report.

GeoTwin AI exists at the intersection of these three trends: **data quality + AI reasoning + spatial/real-time visualization**, applied first to a domain — manufacturing engineering data — where the founder has direct exposure.

## The Core Idea

Most "AI for enterprise data" tools either:

- Bolt a chatbot onto a data warehouse without understanding domain-specific structure (a BOM is not a generic table), or
- Provide powerful but generic BI/visualization tooling that still requires a human to know what question to ask.

GeoTwin AI's premise is different: pair a **domain-aware AI agent** with a **digital twin representation** of the underlying system, so the platform can both *show* the state of the system spatially/visually and *reason* about it — flagging duplicate parts, inconsistent engineering records, or anomalous readings, and letting a user ask follow-up questions in natural language.

## Design Principle: Modular, Not Monolithic

Rather than betting the entire platform on one industry, GeoTwin AI is architected as a set of modules sharing a common core (AI agents, knowledge graph, geospatial engine, analytics layer):

| Module | Status | Focus |
|---|---|---|
| **Manufacturing Intelligence** | First implementation, in active prototyping | BOM quality, duplicate parts, PLM/ERP data readiness |
| **Climate Intelligence** | Planned | Emissions, wildfires, floods, air quality, satellite imagery |
| **Mobility Intelligence** | Planned | Flights, shipping, ports, rail, traffic, supply chains |
| **Infrastructure Intelligence** | Planned | Cities, utilities, energy, transportation, public infrastructure |

This is a deliberate sequencing choice, not a claim that all four modules exist today. See [`docs/roadmap.md`](roadmap.md) for the actual timeline and [`modules/`](../modules/) for what each one is intended to do.

## What GeoTwin AI Is Not

To keep this document honest rather than aspirational marketing:

- It is **not** a general-purpose BI tool competing feature-for-feature with Power BI or Tableau.
- It is **not** a general-purpose data platform competing with Snowflake or Databricks — it is intended to sit *on top of* infrastructure like this, not replace it (see [`docs/technology-stack.md`](technology-stack.md)).
- It is **not**, today, a finished product with paying customers. It is a founder-led prototype in active development.

## Long-Term Direction

If the manufacturing module validates the core hypothesis — that a domain-aware AI agent plus a live spatial/data model materially reduces the time to find and fix data quality issues — the same architecture is intended to extend into climate, mobility, and infrastructure intelligence, each with their own domain-specific agents but sharing the same underlying platform.

That is the bet. It has not yet been proven with real customers, and this document will be updated as evidence comes in — see [`docs/faq.md`](faq.md) for current status and [`docs/singa-application.md`](singa-application.md) for how external validation (incubator support, customer discovery) fits into de-risking this bet.

---

[← Back to README](../README.md) · [Next: Pitch Deck →](pitch-deck.md)
