# AI Agent Workflow

[← Back to README](../README.md) · [← All Architecture Docs](../README.md#architecture) · [← System Design](system-design.md)

> [!NOTE]
> This describes the intended design of the AI agent layer. The Engineering Copilot (Manufacturing module) has an early proof-of-concept implementation; the workflow below represents the target design, not a fully productionized system.

## Table of Contents

- [Design Goal](#design-goal)
- [AI Workflow](#ai-workflow)
- [Agent Composition Per Module](#agent-composition-per-module)
- [Grounding Strategy](#grounding-strategy)
- [Model-Agnostic Design](#model-agnostic-design)
- [Guardrails](#guardrails)

## Design Goal

Each module's AI copilot should be a **domain-aware agent grounded in that module's actual data** — not a generic chatbot with a system prompt bolted on. The agent framework is shared across modules; what differs per module is the toolset, the data it's grounded in, and its instructions.

## AI Workflow

```mermaid
flowchart TD
    Start([User asks a question]) --> Parse[Parse intent & module context]
    Parse --> Route{Which module<br/>agent applies?}
    Route -->|Manufacturing| MFG[Engineering Copilot]
    Route -->|Climate| CLI[Climate Copilot]
    Route -->|Mobility| MOB[Mobility Agent]
    Route -->|Infrastructure| INF[Infrastructure Agent]

    MFG --> Tools[Call domain-specific tools]
    CLI --> Tools
    MOB --> Tools
    INF --> Tools

    Tools --> KG[(Knowledge Graph)]
    Tools --> DQ[(Data Quality Engine)]
    Tools --> Lake[(Lakehouse)]

    KG --> Synth[Synthesize grounded answer]
    DQ --> Synth
    Lake --> Synth

    Synth --> Check{Answer grounded<br/>in retrieved data?}
    Check -->|Yes| Respond([Return answer to user])
    Check -->|No| Fallback[Return insufficient-data notice rather than guess]
    Fallback --> Respond
```

## Agent Composition Per Module

| Module | Agent Name | Example Tools | Status |
|---|---|---|---|
| Manufacturing Intelligence | Engineering Copilot | `find_duplicate_parts`, `get_bom_quality_report`, `explain_flagged_record` | Early proof-of-concept |
| Climate Intelligence | Climate Copilot | `get_emissions_summary`, `get_active_wildfires`, `get_air_quality` | Not built |
| Mobility Intelligence | Mobility Agent | `get_flights_near`, `get_shipping_status`, `get_traffic_conditions` | Not built |
| Infrastructure Intelligence | Infrastructure Agent | `get_utility_status`, `get_infrastructure_alerts` | Not built |

## Grounding Strategy

The core design principle is **grounded answers over confident guesses**:

1. Every agent response is expected to be backed by a tool call against real (or in prototyping, synthetic/representative) data — not the model's parametric knowledge alone.
2. If the underlying data doesn't support a confident answer, the agent is designed to say so rather than fabricate a plausible-sounding response — the same honesty standard applied throughout this repository is intended to be a property of the product itself.
3. Responses that reference specific records (e.g., "part X is a duplicate of part Y") are expected to be traceable back to the actual query that produced them.

## Model-Agnostic Design

The agent orchestration layer is designed to sit above a specific LLM provider, not hard-coded to one — see [`docs/technology-stack.md`](../docs/technology-stack.md#backend--ai) for the reasoning. This matters both for negotiating leverage as a small company and for resilience against a single provider's outages or pricing changes.

## Guardrails

Planned (not all implemented yet) guardrails for the agent layer:

- **Read-only by default** — agents query and reason about data; they do not write back to source PLM/ERP systems without explicit, separate write-access design (not built).
- **Scoped tool access** — each module's agent only has access to that module's tools and data, not a shared, unscoped toolset.
- **No fabricated metrics or claims in agent output** — a direct extension of the honesty principle applied to this repository itself.

---

[← Back to README](../README.md) · [← System Design](system-design.md) · [Next: Data Flow →](data-flow.md)
