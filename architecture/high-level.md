# High-Level Architecture

[← Back to README](../README.md) · [← All Architecture Docs](../README.md#architecture)

> [!NOTE]
> This describes the intended architecture. Components marked "planned" in [`docs/technical-architecture.md`](../docs/technical-architecture.md#what-is-built-vs-planned) are designed, not built.

## Table of Contents

- [System Architecture](#system-architecture)
- [Platform Architecture](#platform-architecture)
- [Design Rationale](#design-rationale)
- [Related Documents](#related-documents)

## System Architecture

```mermaid
graph TB
    subgraph Client["Client"]
        Browser[Web Browser]
    end

    subgraph App["Application Layer"]
        Web[Next.js Web Application]
        API[API Layer]
    end

    subgraph Intelligence["Intelligence Layer"]
        Agents[AI Agent Orchestration]
        DQ[Data Quality Engine]
        KG[Knowledge Graph]
        Pred[Predictive Models]
    end

    subgraph Data["Data Layer"]
        Lake[Databricks Lakehouse]
        PG[(PostgreSQL + PostGIS)]
        Graph[(Graph Database)]
    end

    subgraph Cloud["Cloud Infrastructure"]
        Azure[Microsoft Azure]
    end

    subgraph External["External Systems"]
        LLM[LLM Provider API]
        Sources[Module-Specific Data Sources]
    end

    Browser --> Web
    Web --> API
    API --> Agents
    Agents --> DQ
    Agents --> KG
    Agents --> Pred
    Agents --> LLM
    DQ --> Lake
    KG --> Graph
    Pred --> Lake
    API --> PG
    Lake --> Azure
    PG --> Azure
    Graph --> Azure
    Lake --> Sources
```

## Platform Architecture

GeoTwin AI's platform is structured as a **shared core** with **pluggable modules**, as introduced in [`docs/technical-architecture.md`](../docs/technical-architecture.md):

```mermaid
graph TB
    Core["Shared Platform Core<br/>AI Agents · Knowledge Graph · Geospatial Engine · Data Quality"]

    Core --> M1["Manufacturing Intelligence<br/>(in prototyping)"]
    Core --> M2["Climate Intelligence<br/>(planned)"]
    Core --> M3["Mobility Intelligence<br/>(planned)"]
    Core --> M4["Infrastructure Intelligence<br/>(planned)"]

    M1 --> M1D["PLM / ERP Connectors<br/>BOM Quality Rules<br/>Engineering Copilot"]
    M2 --> M2D["Satellite / Weather Connectors<br/>Emissions Models<br/>Climate Copilot"]
    M3 --> M3D["Flight / Shipping / Traffic Connectors<br/>Supply Chain Analytics"]
    M4 --> M4D["Utility / City Connectors<br/>Public Infrastructure Analytics"]
```

## Design Rationale

| Decision | Why |
|---|---|
| Shared core across modules | Avoids rebuilding AI agent orchestration, knowledge graph, and geospatial rendering for each new domain |
| Built on Azure + Databricks | Reduces infrastructure risk and matches the target enterprise customer's existing stack (see [`docs/technology-stack.md`](../docs/technology-stack.md)) |
| Module-specific connectors, not a universal connector | Each domain's source systems (PLM/ERP vs. satellite feeds vs. traffic APIs) are different enough that a one-size-fits-all connector would be worse than purpose-built ones |
| Model-agnostic LLM integration | Avoids lock-in to a single AI provider as the model landscape evolves rapidly |

## Related Documents

- [`architecture/system-design.md`](system-design.md) — component-level detail and user journey
- [`architecture/ai-agents.md`](ai-agents.md) — how the AI agent/copilot layer works
- [`architecture/data-flow.md`](data-flow.md) — how data moves through the system
- [`architecture/deployment.md`](deployment.md) — deployment topology

---

[← Back to README](../README.md) · [Next: System Design →](system-design.md)
