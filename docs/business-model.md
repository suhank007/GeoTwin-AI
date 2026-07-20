# Business Model

[← Back to README](../README.md)

> [!NOTE]
> This document describes the intended business model. No pricing has been tested with real customers, no contracts exist, and figures below are illustrative structure, not commitments or historical results.

## Table of Contents

- [Overview](#overview)
- [Revenue Streams](#revenue-streams)
- [Illustrative Pricing Structure](#illustrative-pricing-structure)
- [Go-to-Market Motion](#go-to-market-motion)
- [Unit Economics — Current State](#unit-economics--current-state)
- [Why This Model, Not Another](#why-this-model-not-another)

## Overview

GeoTwin AI is designed as a **B2B software platform**, monetized primarily through recurring subscription revenue, with services revenue as a near-term bridge while the product is young and implementations require hands-on support.

```mermaid
flowchart LR
    A[Core SaaS Subscription] --> E[Recurring Revenue Base]
    B[Enterprise Licensing] --> E
    C[Implementation Services] --> F[Near-Term Bridge Revenue]
    D[AI Consulting] --> F
    G[Premium AI Modules] --> E
    H[Training] --> F
    I[Enterprise Support] --> E
    J[Future Marketplace] -.not active yet.-> K[Long-Term Optionality]
```

## Revenue Streams

| Stream | Description | Term |
|---|---|---|
| **Software as a Service** | Core platform subscription — access to modules, dashboards, and AI copilots | Near-term |
| **Enterprise Licensing** | Self-hosted or dedicated-tenant deployment for organizations with strict data residency/security requirements | Near-term |
| **Implementation Services** | Onboarding, data integration, and configuration work to connect a customer's PLM/ERP/data sources | Near-term (bridge) |
| **AI Consulting** | Domain-specific advisory drawing on the founder's Data Analytics/BI/AI consulting background (via Bivonix) | Near-term (bridge) |
| **Premium AI Modules** | Advanced copilots or predictive models sold as add-ons to the core subscription | Mid-term |
| **Training** | Enablement for customer teams adopting the platform | Mid-term |
| **Enterprise Support** | SLA-backed support tiers for larger deployments | Mid-term |
| **Future Marketplace** | Third-party or community-built modules/connectors, revenue-shared | Long-term, not active |

## Illustrative Pricing Structure

> [!IMPORTANT]
> The figures below are a placeholder structure to illustrate how tiers *would* be organized, not published or tested pricing. No customer has been quoted any of these numbers.

| Tier | Intended For | Illustrative Structure |
|---|---|---|
| **Starter** | Small teams evaluating one module | Per-seat, monthly |
| **Professional** | Departmental deployment, one or more modules | Per-seat or per-module, annual |
| **Enterprise** | Org-wide deployment, custom integrations, SLA | Custom, annual contract |

Actual pricing will be set based on real customer discovery, not assumed here.

## Go-to-Market Motion

The near-term go-to-market plan, in priority order:

1. **Design partnerships** — work directly with a small number of organizations (starting in manufacturing/PLM) willing to pilot the Manufacturing Intelligence module against real or representative data, in exchange for early access and influence on the roadmap.
2. **Founder-led sales** — direct outreach leveraging the founder's existing network and Bivonix consulting relationships, rather than paid acquisition.
3. **Content and credibility** — public documentation (this repository included), written analysis, and demonstrable technical depth as the primary top-of-funnel, rather than advertising spend the project cannot yet justify.

## Unit Economics — Current State

There are no unit economics to report. CAC, LTV, churn, and margin figures require paying customers, which do not yet exist. This section will be populated with real numbers once there is real revenue to measure — not modeled hypotheticals presented as fact.

## Why This Model, Not Another

Two deliberate choices, and the reasoning behind them:

- **SaaS-first, not services-first, as the long-term model.** Services revenue is useful early to fund development and build domain expertise, but the target state is a scalable software subscription — services alone don't scale the way the platform vision requires.
- **Enterprise licensing kept as an option, not the default.** Manufacturing, government, and infrastructure customers often require on-premise or dedicated-tenant deployment for data residency and security reasons. Rather than exclude that segment, licensing is offered as an alternative to the default multi-tenant SaaS product — see [`docs/market-analysis.md`](market-analysis.md#entry-market-manufacturing-data-quality--plm-analytics) for why this segment matters.

---

[← Back to README](../README.md) · [← Pitch Deck](pitch-deck.md) · [Next: Market Analysis →](market-analysis.md)
