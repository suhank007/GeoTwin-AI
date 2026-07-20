# System Design

[← Back to README](../README.md) · [← All Architecture Docs](../README.md#architecture) · [← High-Level Architecture](high-level.md)

## Table of Contents

- [Component Breakdown](#component-breakdown)
- [Module Relationships](#module-relationships)
- [User Journey](#user-journey)
- [Component Responsibilities](#component-responsibilities)

## Component Breakdown

```mermaid
classDiagram
    class WebApplication {
        +renderDashboard()
        +renderDigitalTwin()
        +renderCopilotUI()
    }
    class APILayer {
        +authenticate()
        +routeRequest()
    }
    class AgentOrchestration {
        +resolveAgent(module)
        +runConversation()
        +callTools()
    }
    class DataQualityEngine {
        +runQualityChecks(dataset)
        +detectDuplicates(dataset)
    }
    class KnowledgeGraph {
        +upsertEntity()
        +queryRelationships()
    }
    class IngestionLayer {
        +connectSource(system)
        +normalizeRecords()
    }
    class Lakehouse {
        +store(records)
        +query(filter)
    }

    WebApplication --> APILayer
    APILayer --> AgentOrchestration
    AgentOrchestration --> DataQualityEngine
    AgentOrchestration --> KnowledgeGraph
    DataQualityEngine --> Lakehouse
    KnowledgeGraph --> Lakehouse
    IngestionLayer --> Lakehouse
```

## Module Relationships

How the four platform modules relate to the shared core and to each other:

```mermaid
graph TD
    Core["Shared Core<br/>(Agents, Knowledge Graph, Geospatial Engine, Data Quality)"]

    Manufacturing["Manufacturing Intelligence"]
    Climate["Climate Intelligence"]
    Mobility["Mobility Intelligence"]
    Infrastructure["Infrastructure Intelligence"]

    Core -.provides shared services.-> Manufacturing
    Core -.provides shared services.-> Climate
    Core -.provides shared services.-> Mobility
    Core -.provides shared services.-> Infrastructure

    Manufacturing -."parts location" hypothesis.-> Mobility
    Climate -."city-scale environmental context" hypothesis.-> Infrastructure
    Mobility -."shared geospatial layer" hypothesis.-> Infrastructure

    style Core fill:#1f2937,color:#fff
```

> [!NOTE]
> The dotted cross-module relationships (e.g., Manufacturing → Mobility) are product hypotheses about natural expansion paths for a customer, not built integrations.

## User Journey

A representative journey through the Manufacturing Intelligence module — the only module with real (prototype) functionality today:

```mermaid
journey
    title Manufacturing Intelligence — User Journey (Prototype)
    section Onboarding
        Connect PLM/ERP data source: 3: User
        Review initial data quality scan: 4: User
    section Daily Use
        Open dashboard: 5: User
        View flagged BOM inconsistencies: 4: User
        Ask Engineering Copilot a follow-up question: 5: User
        Resolve or dismiss a flagged issue: 4: User
    section Ongoing
        Receive proactive alert on new anomaly: 4: User
        Review trend in data quality over time: 5: User
```

## Component Responsibilities

| Component | Responsibility | Status |
|---|---|---|
| Web Application | Renders dashboards, digital twin viewer, and copilot chat UI | In prototyping |
| API Layer | Authenticates requests, routes them to the intelligence layer | In prototyping |
| Agent Orchestration | Resolves which module-specific agent to use, manages conversation state, calls tools | Early proof-of-concept |
| Data Quality Engine | Runs module-specific quality/duplicate-detection rules | In prototyping (Manufacturing rules only) |
| Knowledge Graph | Models entities and relationships for cross-record reasoning | Design stage |
| Ingestion Layer | Connects to and normalizes data from source systems | Design stage, no real connectors built yet |
| Lakehouse | Central data store for structured and semi-structured data | Planned (Databricks) |

---

[← Back to README](../README.md) · [← High-Level Architecture](high-level.md) · [Next: AI Agents →](ai-agents.md)
