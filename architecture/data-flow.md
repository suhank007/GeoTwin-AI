# Data Flow

[← Back to README](../README.md) · [← All Architecture Docs](../README.md#architecture) · [← AI Agents](ai-agents.md)

> [!NOTE]
> This describes the intended data flow. In current prototyping, source systems are synthetic/representative datasets — no real customer source system is connected.

## Table of Contents

- [End-to-End Data Flow](#end-to-end-data-flow)
- [Ingestion Stage](#ingestion-stage)
- [Processing Stage](#processing-stage)
- [Serving Stage](#serving-stage)
- [Data Freshness](#data-freshness)

## End-to-End Data Flow

```mermaid
flowchart LR
    subgraph Sources["Source Systems"]
        S1[PLM / ERP]
        S2[Satellite / Weather APIs]
        S3[Flight / Shipping Feeds]
        S4[Utility / City Systems]
    end

    subgraph Ingestion["Ingestion"]
        Connectors[Module Connectors]
        Normalize[Normalization]
    end

    subgraph Storage["Storage"]
        Lake[(Databricks Lakehouse)]
        Geo[(PostgreSQL + PostGIS)]
        Graph[(Knowledge Graph)]
    end

    subgraph Processing["Processing"]
        DQ[Data Quality Checks]
        MLModels[Predictive Models]
        KGBuild[Knowledge Graph Builder]
    end

    subgraph Serving["Serving"]
        API[API Layer]
        Agents[AI Agents]
    end

    subgraph Presentation["Presentation"]
        Dashboard[Dashboards]
        Twin[Digital Twin Viewer]
        Chat[Copilot Chat]
    end

    S1 --> Connectors
    S2 --> Connectors
    S3 --> Connectors
    S4 --> Connectors
    Connectors --> Normalize
    Normalize --> Lake
    Normalize --> Geo
    Lake --> DQ
    Lake --> MLModels
    Lake --> KGBuild
    KGBuild --> Graph
    DQ --> API
    MLModels --> API
    Graph --> API
    Geo --> API
    API --> Agents
    API --> Dashboard
    API --> Twin
    Agents --> Chat
```

## Ingestion Stage

| Step | Description |
|---|---|
| **Connect** | Module-specific connectors authenticate against source systems (PLM/ERP APIs, public satellite/weather APIs, tracking feeds, utility systems) |
| **Extract** | Raw records are pulled on a schedule or via streaming, depending on the source |
| **Normalize** | Records are transformed into a common internal schema so downstream processing doesn't need to know the original source format |

## Processing Stage

| Step | Description |
|---|---|
| **Data Quality Checks** | Module-specific rules run against normalized data (e.g., duplicate part detection for Manufacturing) |
| **Knowledge Graph Build** | Entities and relationships are extracted and written into the graph store, enabling cross-record reasoning |
| **Predictive Models** | Where applicable, models generate forward-looking insights (e.g., anomaly likelihood) — largely a planned capability, not yet built |

## Serving Stage

| Step | Description |
|---|---|
| **API Layer** | Exposes processed data and quality findings to the frontend and to AI agents |
| **AI Agents** | Query the API layer via tools (see [`architecture/ai-agents.md`](ai-agents.md)) to answer natural language questions |
| **Dashboards / Digital Twin / Chat** | Present the same underlying data through three complementary views: structured dashboards, spatial/3D visualization, and conversational interaction |

## Data Freshness

Target freshness varies intentionally by module, since the underlying data changes at different rates:

| Module | Representative Update Cadence (Target) |
|---|---|
| Manufacturing Intelligence | Near real-time to daily, depending on source system integration frequency |
| Climate Intelligence | Minutes to hours, depending on data source (e.g., weather vs. satellite imagery) |
| Mobility Intelligence | Near real-time (tracking feeds) |
| Infrastructure Intelligence | Minutes to hours, depending on utility/city system integration |

These are design targets, not measured production SLAs — no production deployment exists yet.

---

[← Back to README](../README.md) · [← AI Agents](ai-agents.md) · [Next: Deployment →](deployment.md)
