# Technology Stack

[← Back to README](../README.md)

> [!NOTE]
> This describes the intended and in-progress technology stack for the prototype. Some components are already in use in early prototyping; others are planned choices consistent with the architecture in [`architecture/`](../architecture/). This is not a claim that a finished, production-grade system exists today.

## Table of Contents

- [Stack Overview](#stack-overview)
- [Frontend & Visualization](#frontend--visualization)
- [Backend & AI](#backend--ai)
- [Data & Cloud Infrastructure](#data--cloud-infrastructure)
- [DevOps & Tooling](#devops--tooling)
- [Why These Choices](#why-these-choices)

## Stack Overview

```mermaid
graph LR
    subgraph Frontend
        A[Next.js / React]
        B[Geospatial 3D Engine]
        C[Tailwind CSS]
    end
    subgraph Backend
        D[Python Services]
        E[AI Agent Orchestration]
        F[API Layer]
    end
    subgraph Data_and_Cloud["Data & Cloud"]
        G[Azure]
        H[Databricks Lakehouse]
        I[PostgreSQL + PostGIS]
        J[Knowledge Graph Store]
    end
    A --> F
    B --> F
    F --> D
    D --> E
    D --> G
    D --> H
    D --> I
    D --> J
```

## Frontend & Visualization

| Component | Technology | Purpose |
|---|---|---|
| Web application framework | Next.js (React, TypeScript) | Core web application, dashboards, module UIs |
| Styling | Tailwind CSS | Consistent, maintainable UI styling |
| Geospatial / digital twin rendering | 3D geospatial engine (Cesium-class) | Real-time spatial visualization of the digital twin |
| State/data fetching | React Query (or equivalent) | Client-side data synchronization with backend services |

## Backend & AI

| Component | Technology | Purpose |
|---|---|---|
| AI/ML services | Python (FastAPI-class framework) | Serving AI agents, data quality checks, predictive models |
| AI agent orchestration | LLM-based agent framework | Grounding the copilot in module-specific data and tools |
| Language model provider | Leading LLM API provider(s) | Natural language reasoning and copilot conversations |
| Web API layer | Node.js / TypeScript | Application-facing API layer connecting frontend to backend services |

> [!NOTE]
> GeoTwin AI is designed to be **model-agnostic** where practical — the architecture should not hard-depend on a single LLM vendor, to avoid lock-in as the underlying model landscape evolves.

## Data & Cloud Infrastructure

| Component | Technology | Purpose |
|---|---|---|
| Cloud platform | Microsoft Azure | Core cloud infrastructure — compute, storage, identity |
| Data engineering / lakehouse | Databricks | Ingestion, transformation, and unified storage for structured + semi-structured data across modules |
| Relational + geospatial database | PostgreSQL with PostGIS | Structured application data and geospatial queries |
| Knowledge graph store | Graph database (evaluation in progress) | Entity/relationship modeling for duplicate detection and cross-record reasoning |
| Business intelligence (internal/embedded) | Power BI | Where classical BI reporting is the right tool alongside the AI-native experience |

This stack is a direct reflection of the founder's existing depth in **Azure, Databricks, and Power BI** (see [README — Founder](../README.md#founder)) — the platform is built on tools already well understood, rather than adopting unfamiliar infrastructure for its own sake.

## DevOps & Tooling

| Component | Technology | Purpose |
|---|---|---|
| Version control | Git / GitHub | Source control, this repository |
| CI/CD | GitHub Actions | Build, test, and deployment automation as the codebase matures |
| Containerization | Docker | Consistent local and deployed environments |
| Infrastructure as Code | Terraform or Azure-native IaC (evaluation in progress) | Reproducible cloud infrastructure once real deployments exist |

## Why These Choices

- **Azure + Databricks, not a from-scratch data platform** — because reinventing cloud data infrastructure would be a poor use of a solo founder's time, and because most target enterprise customers already run on one of these platforms, lowering integration friction.
- **Next.js + a geospatial 3D engine, not a generic dashboard library** — because the digital twin visualization is a core differentiator (see [`docs/competitive-analysis.md`](competitive-analysis.md)), not a nice-to-have chart.
- **Python for AI/ML services** — the dominant ecosystem for LLM tooling, agent frameworks, and data science libraries, which matters more here than raw runtime performance.
- **Model-agnostic AI layer** — LLM providers and pricing are evolving quickly; hard-coupling the platform to one vendor would be a real business risk.

---

[← Back to README](../README.md) · [← Technical Architecture](technical-architecture.md) · [Next: FAQ →](faq.md)
