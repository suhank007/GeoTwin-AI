# Technical Architecture (Overview)

[← Back to README](../README.md)

> [!NOTE]
> This is a product-level overview. For detailed diagrams and system design, see the [`architecture/`](../architecture/) folder — specifically [`architecture/high-level.md`](../architecture/high-level.md), [`architecture/system-design.md`](../architecture/system-design.md), [`architecture/ai-agents.md`](../architecture/ai-agents.md), [`architecture/data-flow.md`](../architecture/data-flow.md), and [`architecture/deployment.md`](../architecture/deployment.md).

## Table of Contents

- [Architectural Philosophy](#architectural-philosophy)
- [Layered View](#layered-view)
- [Shared Core vs. Module-Specific Logic](#shared-core-vs-module-specific-logic)
- [Data Sources by Module](#data-sources-by-module)
- [Key Architectural Decisions](#key-architectural-decisions)
- [What Is Built vs. Planned](#what-is-built-vs-planned)

## Architectural Philosophy

Three principles guide every architectural decision in GeoTwin AI:

1. **Build on top of proven infrastructure, don't reinvent it.** Cloud data platforms, geospatial rendering engines, and LLM providers are treated as foundation, not something to compete with — see [`docs/technology-stack.md`](technology-stack.md).
2. **Shared core, pluggable modules.** AI agents, the knowledge graph, the geospatial engine, and the analytics layer are built once and reused across Manufacturing, Climate, Mobility, and Infrastructure Intelligence — each module supplies domain-specific data connectors and agent instructions, not a separate platform.
3. **Design for real-time and spatial by default.** Rather than treating maps/3D visualization as an add-on, the platform's data model is geospatial and time-aware from the start.

## Layered View

```mermaid
graph TB
    subgraph Presentation["Presentation Layer"]
        UI[Web Application]
        Twin[Digital Twin / Geospatial Viewer]
        Copilot[AI Copilot Interface]
    end

    subgraph Intelligence["Intelligence Layer"]
        Agents[AI Agents]
        KG[Knowledge Graph]
        ML[Predictive Models]
        DQ[Data Quality Engine]
    end

    subgraph Data["Data Layer"]
        Ingest[Ingestion & Connectors]
        Lakehouse[Data Lakehouse]
        Geo[Geospatial Data Store]
    end

    subgraph Sources["Source Systems (Module-Dependent)"]
        PLM[PLM / ERP]
        Sat[Satellite / Weather / Climate Feeds]
        Trans[Transport / Logistics Feeds]
        Infra[Infrastructure / Utility Systems]
    end

    UI --> Agents
    Twin --> Geo
    Copilot --> Agents
    Agents --> KG
    Agents --> ML
    Agents --> DQ
    KG --> Lakehouse
    ML --> Lakehouse
    DQ --> Lakehouse
    Lakehouse --> Ingest
    Geo --> Ingest
    Ingest --> PLM
    Ingest --> Sat
    Ingest --> Trans
    Ingest --> Infra
```

## Shared Core vs. Module-Specific Logic

| Layer | Shared Across All Modules | Module-Specific |
|---|---|---|
| Presentation (UI, digital twin viewer, copilot UI) | ✅ | Module-specific dashboards/views |
| AI Agents | ✅ (agent framework) | Module-specific instructions/tools (e.g., "Engineering Copilot" vs. "Climate Copilot") |
| Knowledge Graph | ✅ (graph engine) | Module-specific entity/relationship schemas |
| Data Quality Engine | ✅ | Module-specific quality rules (e.g., BOM duplicate detection vs. sensor anomaly detection) |
| Ingestion & Connectors | ✅ (framework) | Module-specific source connectors |

This is the core architectural bet described in [`docs/vision.md`](vision.md#design-principle-modular-not-monolithic): build the shared core once, prove it in Manufacturing, then extend it.

## Data Sources by Module

| Module | Representative Data Sources |
|---|---|
| Manufacturing Intelligence | PLM systems, ERP systems, BOM exports |
| Climate Intelligence | Satellite imagery providers, public weather/climate APIs, emissions datasets |
| Mobility Intelligence | Flight/shipping/rail tracking feeds, traffic data |
| Infrastructure Intelligence | Utility/energy systems, public infrastructure datasets |

> [!NOTE]
> These are representative categories of sources, not confirmed vendor integrations. No data-sharing agreement or partnership with any named or implied data provider exists at this stage.

## Key Architectural Decisions

- **Geospatial engine over generic BI charting** — because a core differentiator is spatial/3D representation of the underlying system (a digital twin), not another chart library.
- **Agent framework over a single monolithic prompt** — so each module's AI copilot can be given domain-specific tools and context without duplicating the underlying reasoning infrastructure.
- **Lakehouse architecture over a traditional data warehouse** — chosen specifically because it supports both the structured analytics (BOM/ERP records) and semi-structured/streaming data (satellite, sensor, tracking feeds) that different modules require, without maintaining separate systems.

## What Is Built vs. Planned

> [!IMPORTANT]
> Honest status check: as of this writing, the Manufacturing Intelligence module is in active prototyping. The Climate, Mobility, and Infrastructure modules are architectural placeholders — designed for, not built. See [`docs/roadmap.md`](roadmap.md) for sequencing.

---

[← Back to README](../README.md) · [← Roadmap](roadmap.md) · [Next: Technology Stack →](technology-stack.md)
