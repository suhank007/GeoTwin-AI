<div align="center">

<img src="assets/banner-placeholder.svg" alt="GeoTwin AI banner" width="100%" />

# GeoTwin AI

### AI Decision Intelligence Platform

[![Status](https://img.shields.io/badge/status-early--stage%20prototype-orange)](docs/faq.md#project-status)
[![Stage](https://img.shields.io/badge/stage-pre--seed%20%7C%20pre--revenue-orange)](docs/funding-plan.md)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Docs](https://img.shields.io/badge/docs-in%20repository-informational)](#documentation)
[![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen)](CONTRIBUTING.md)
[![Made in Paris](https://img.shields.io/badge/made%20in-Paris%2C%20France-9cf)](https://bivonix.com)

**[bivonix.com](https://bivonix.com)** · Founder: **Ankit Parihar**

</div>

---

> [!IMPORTANT]
> **GeoTwin AI is under active development.** This repository is a founder-led, early-stage prototype. There are **no customers, no funding, no investors, and no partnerships** at this stage — nothing in this repository should be read as a claim otherwise. See [Project Status](#project-status) and [`docs/faq.md`](docs/faq.md) for a direct, honest account of where things stand.

## Table of Contents

- [Introduction](#introduction)
- [Vision](#vision)
- [The Problem](#the-problem)
- [The Solution](#the-solution)
- [Platform Modules](#platform-modules)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Features](#features)
- [Roadmap](#roadmap)
- [Business Model](#business-model)
- [Sustainability](#sustainability)
- [Repository Structure](#repository-structure)
- [Documentation](#documentation)
- [Getting Started](#getting-started)
- [Screenshots](#screenshots)
- [Demo](#demo)
- [Project Status](#project-status)
- [Founder](#founder)
- [Why SINGA](#why-singa)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)
- [Future Vision](#future-vision)

## Introduction

**GeoTwin AI** is an AI-powered decision intelligence platform that turns complex enterprise and environmental data into actionable insight, by combining **AI agents**, **knowledge graphs**, **geospatial digital twins**, and **real-time analytics** into a single, modular platform.

The first implementation focuses on **manufacturing data quality** — a concrete, well-understood problem with direct founder domain exposure. Future modules extend the same architecture into **climate**, **mobility**, and **infrastructure intelligence**.

This repository is public because building in the open — with an honest account of what exists and what doesn't — is a deliberate choice, not a formality.

## Vision

> Rather than focusing on one industry, GeoTwin AI is designed as a modular platform — a shared core of AI agents, knowledge graphs, geospatial intelligence, and analytics, applied module by module to different domains.

Read the full reasoning in [`docs/vision.md`](docs/vision.md), including why manufacturing first, what GeoTwin AI deliberately *isn't*, and the long-term direction if the core hypothesis validates.

## The Problem

Organizations generate more data than any team can manually review, validate, or act on:

- Poor data quality, duplicate records, and disconnected systems
- Slow, manual decision-making and reporting
- Fragmented information and limited visibility across systems
- Inefficient collaboration between engineering, operations, and leadership

Decision-makers spend disproportionate time **searching and validating** data instead of **acting** on it. This is not a data volume problem — it is a trust and accessibility problem.

## The Solution

GeoTwin AI provides:

<table>
<tr>
<td width="33%" valign="top">

**🧠 AI Decision Intelligence**
- AI Copilots grounded in real data
- Conversational AI, not generic chat
- Recommendation engine

</td>
<td width="33%" valign="top">

**🌍 Geospatial & Real-Time**
- Digital twin visualization
- Interactive maps
- Real-time dashboards

</td>
<td width="33%" valign="top">

**📊 Data Intelligence**
- Predictive analytics
- Knowledge graph search
- Data quality monitoring

</td>
</tr>
</table>

See [`architecture/`](architecture/) for how these pieces fit together technically.

## Platform Modules

GeoTwin AI is built as a **modular platform**, not a single-industry tool.

```mermaid
graph LR
    Core["Shared Platform Core"] --> M1["🏭 Manufacturing<br/>Intelligence<br/><sub>in prototyping</sub>"]
    Core --> M2["🌦️ Climate<br/>Intelligence<br/><sub>planned</sub>"]
    Core --> M3["✈️ Mobility<br/>Intelligence<br/><sub>planned</sub>"]
    Core --> M4["🏙️ Infrastructure<br/>Intelligence<br/><sub>planned</sub>"]
```

| Module | Status | Focus | Detail |
|---|:---:|---|---|
| **1. Manufacturing Intelligence** | 🟢 In prototyping | BOM Quality, Duplicate Parts, Engineering Data Quality, PLM Analytics, ERP Readiness, Engineering Copilot | [`modules/manufacturing.md`](modules/manufacturing.md) |
| **2. Climate Intelligence** | ⚪ Planned | Carbon Emissions, Wildfires, Floods, Air Quality, Weather, Heatwaves, Deforestation, Satellite Imagery, Climate Copilot | [`modules/climate.md`](modules/climate.md) |
| **3. Mobility Intelligence** | ⚪ Planned | Flights, Shipping, Ports, Rail, Traffic, Supply Chains | [`modules/mobility.md`](modules/mobility.md) |
| **4. Infrastructure Intelligence** | ⚪ Planned | Cities, Utilities, Energy, Transportation, Public Infrastructure | [`modules/infrastructure.md`](modules/infrastructure.md) |

## Architecture

<details>
<summary><strong>System Architecture (click to expand)</strong></summary>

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
```

Full detail: [`architecture/high-level.md`](architecture/high-level.md)

</details>

<details>
<summary><strong>AI Agent Workflow (click to expand)</strong></summary>

```mermaid
flowchart TD
    Start([User asks a question]) --> Route{Which module<br/>agent applies?}
    Route -->|Manufacturing| MFG[Engineering Copilot]
    Route -->|Climate| CLI[Climate Copilot]
    Route -->|Mobility| MOB[Mobility Agent]
    Route -->|Infrastructure| INF[Infrastructure Agent]
    MFG --> Tools[Call domain-specific tools]
    CLI --> Tools
    MOB --> Tools
    INF --> Tools
    Tools --> Synth[Synthesize grounded answer]
    Synth --> Respond([Return answer to user])
```

Full detail: [`architecture/ai-agents.md`](architecture/ai-agents.md)

</details>

<details>
<summary><strong>Data Flow (click to expand)</strong></summary>

```mermaid
flowchart LR
    Sources[Source Systems] --> Ingestion[Ingestion & Normalization]
    Ingestion --> Storage[(Lakehouse / PostGIS / Knowledge Graph)]
    Storage --> Processing[Quality Checks · Models · Graph Build]
    Processing --> Serving[API + AI Agents]
    Serving --> Presentation[Dashboards · Digital Twin · Copilot Chat]
```

Full detail: [`architecture/data-flow.md`](architecture/data-flow.md)

</details>

<details>
<summary><strong>Deployment Architecture (click to expand)</strong></summary>

```mermaid
graph TB
    Users[Users] --> WebApp[Web Application]
    WebApp --> APIService[API Service]
    APIService --> AgentService[Agent Orchestration]
    APIService --> DataTier[(Databricks · PostgreSQL+PostGIS · Graph DB)]
    AgentService --> LLM[LLM Provider API]
```

> [!IMPORTANT]
> No production deployment exists today — this is intended topology. Full detail: [`architecture/deployment.md`](architecture/deployment.md)

</details>

All architecture documentation: [`architecture/`](architecture/) → [high-level](architecture/high-level.md) · [system design](architecture/system-design.md) · [AI agents](architecture/ai-agents.md) · [data flow](architecture/data-flow.md) · [deployment](architecture/deployment.md)

## Technology Stack

| Layer | Technology |
|---|---|
| **Frontend** | Next.js (React, TypeScript), Tailwind CSS, geospatial 3D engine |
| **Backend / AI** | Python (FastAPI-class), LLM-based agent orchestration, Node.js API layer |
| **Data & Cloud** | Microsoft Azure, Databricks (lakehouse), PostgreSQL + PostGIS, Power BI |
| **DevOps** | Git/GitHub, GitHub Actions (planned), Docker |

This stack directly reflects the founder's existing depth in **Azure, Databricks, and Power BI**. Full detail and rationale: [`docs/technology-stack.md`](docs/technology-stack.md).

## Features

- 🧠 AI Decision Intelligence & Copilots
- 📊 Real-Time Dashboards
- 🌍 Digital Twin Visualization
- 🔮 Predictive Analytics
- 🔗 Knowledge Graph Search
- ✅ Data Quality Monitoring
- 🗺️ Geospatial Intelligence & Interactive Maps
- 💬 Conversational AI
- 🎯 Recommendation Engine

> [!NOTE]
> These describe platform capabilities by design intent. Current implementation status is tracked per-module in [Platform Modules](#platform-modules) — only Manufacturing Intelligence has active prototype work today.

## Roadmap

```mermaid
timeline
    title GeoTwin AI Roadmap
    2026 : Prototype
         : Customer Discovery
         : Validation
         : MVP
         : Pilot Demonstrations
    2027 : Pilot Customers
         : Commercial MVP
         : Enterprise Integrations
         : AI Copilot
    2028 : European Expansion
         : Climate Module
         : Marketplace
         : Enterprise AI Platform
```

Full detail, including what would change this roadmap: [`docs/roadmap.md`](docs/roadmap.md)

## Business Model

| Stream | Term |
|---|---|
| Software as a Service | Near-term |
| Enterprise Licensing | Near-term |
| Implementation Services | Near-term (bridge) |
| AI Consulting | Near-term (bridge) |
| Premium AI Modules | Mid-term |
| Training | Mid-term |
| Enterprise Support | Mid-term |
| Future Marketplace | Long-term, not active |

No pricing has been tested with real customers. Full detail: [`docs/business-model.md`](docs/business-model.md) · Market context: [`docs/market-analysis.md`](docs/market-analysis.md) · Competitive positioning: [`docs/competitive-analysis.md`](docs/competitive-analysis.md)

## Sustainability

GeoTwin AI's sustainability case follows from solving the core operational problem well: better data quality → less material waste and rework → more efficient resource use → an indirect, plausible (not yet measured) reduction in operational carbon footprint. The Climate Intelligence module extends this into environmental awareness directly.

> [!NOTE]
> These are reasoned impact pathways, not measured outcomes — see [`docs/sustainability.md`](docs/sustainability.md) for the honest breakdown of what's well-supported versus speculative.

## Repository Structure

```mermaid
graph TD
    Root["GeoTwin-AI/"]
    Root --> Readme[README.md]
    Root --> License[LICENSE]
    Root --> Contributing[CONTRIBUTING.md]
    Root --> Changelog[CHANGELOG.md]
    Root --> CoC[CODE_OF_CONDUCT.md]
    Root --> Security[SECURITY.md]

    Root --> Docs["docs/"]
    Docs --> D1[vision.md]
    Docs --> D2[pitch-deck.md]
    Docs --> D3[business-model.md]
    Docs --> D4[market-analysis.md]
    Docs --> D5[competitive-analysis.md]
    Docs --> D6[roadmap.md]
    Docs --> D7[technical-architecture.md]
    Docs --> D8[technology-stack.md]
    Docs --> D9[faq.md]
    Docs --> D10[funding-plan.md]
    Docs --> D11[singa-application.md]
    Docs --> D12[sustainability.md]

    Root --> Modules["modules/"]
    Modules --> M1[manufacturing.md]
    Modules --> M2[climate.md]
    Modules --> M3[mobility.md]
    Modules --> M4[infrastructure.md]

    Root --> Arch["architecture/"]
    Arch --> A1[high-level.md]
    Arch --> A2[system-design.md]
    Arch --> A3[ai-agents.md]
    Arch --> A4[data-flow.md]
    Arch --> A5[deployment.md]

    Root --> Assets["assets/"]
    Assets --> AS1[logo-placeholder.svg]
    Assets --> AS2[banner-placeholder.svg]
    Assets --> AS3[screenshots/]
    Assets --> AS4[demo/]

    Root --> GH[".github/"]
```

```text
GeoTwin-AI/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── docs/
│   ├── vision.md
│   ├── pitch-deck.md
│   ├── business-model.md
│   ├── market-analysis.md
│   ├── competitive-analysis.md
│   ├── roadmap.md
│   ├── technical-architecture.md
│   ├── technology-stack.md
│   ├── faq.md
│   ├── funding-plan.md
│   ├── singa-application.md
│   └── sustainability.md
├── modules/
│   ├── manufacturing.md
│   ├── climate.md
│   ├── mobility.md
│   └── infrastructure.md
├── architecture/
│   ├── high-level.md
│   ├── system-design.md
│   ├── ai-agents.md
│   ├── data-flow.md
│   └── deployment.md
├── assets/
│   ├── logo-placeholder.svg
│   ├── banner-placeholder.svg
│   ├── screenshots/
│   └── demo/
└── .github/
    ├── ISSUE_TEMPLATE/
    └── PULL_REQUEST_TEMPLATE.md
```

## Documentation

| Category | Documents |
|---|---|
| **Strategy** | [Vision](docs/vision.md) · [Pitch Deck](docs/pitch-deck.md) · [Business Model](docs/business-model.md) · [Market Analysis](docs/market-analysis.md) · [Competitive Analysis](docs/competitive-analysis.md) · [Roadmap](docs/roadmap.md) |
| **Technical** | [Technical Architecture](docs/technical-architecture.md) · [Technology Stack](docs/technology-stack.md) · [Architecture Diagrams](architecture/) |
| **Modules** | [Manufacturing](modules/manufacturing.md) · [Climate](modules/climate.md) · [Mobility](modules/mobility.md) · [Infrastructure](modules/infrastructure.md) |
| **Company** | [FAQ](docs/faq.md) · [Funding Plan](docs/funding-plan.md) · [Why SINGA](docs/singa-application.md) · [Sustainability](docs/sustainability.md) |
| **Governance** | [Contributing](CONTRIBUTING.md) · [Code of Conduct](CODE_OF_CONDUCT.md) · [Security](SECURITY.md) · [Changelog](CHANGELOG.md) |

## Getting Started

> [!NOTE]
> The application codebase is still an early, fast-moving prototype. There is no stable local setup to document yet — this section will be filled in with real, tested instructions (environment variables, dependencies, sample/synthetic data) once one exists, rather than aspirational steps that may not work.

What's true today:

- This repository is primarily **documentation, architecture, and planning** at this stage.
- Any future local setup instructions will use **synthetic or public/open data only** — never real customer data (see [`SECURITY.md`](SECURITY.md#data-handling)).
- Check [`CHANGELOG.md`](CHANGELOG.md) and [`docs/roadmap.md`](docs/roadmap.md) for progress toward a runnable prototype.

## Screenshots

<div align="center">

*No screenshots yet — the prototype does not have a finished UI to capture.*

*This section will be populated as the [Manufacturing Intelligence module](modules/manufacturing.md) matures. See [`assets/screenshots/`](assets/screenshots/).*

</div>

## Demo

<div align="center">

*No demo yet.*

*A recorded walkthrough or hosted preview will be linked here once available. See [`assets/demo/`](assets/demo/) and the 2026 "Pilot Demonstrations" milestone in [`docs/roadmap.md`](docs/roadmap.md).*

</div>

## Project Status

> [!IMPORTANT]
> **Honest, current status — updated as things change, not as things are hoped for:**

| | Status |
|---|---|
| Product | Early-stage prototype, Manufacturing Intelligence module only |
| Customers | None |
| Revenue | None |
| Funding | None raised, no investors |
| Partnerships | None |
| Certifications | None |
| Team | Solo founder |

See [`docs/faq.md`](docs/faq.md#project-status) for more detail.

## Founder

**Ankit Parihar**

- 🎓 Graduate, **Toulouse Business School** — Grande École Program
- 💼 Internship: **Liebherr Aerospace**
- 📊 Professional experience across **Data Analytics, Business Intelligence, Digital Transformation, AI, Data Engineering, and Business Consulting**
- 🏭 Direct exposure to **manufacturing, engineering data, and PLM** environments
- 🚀 Also founder of **[Bivonix](https://bivonix.com)**, a data/AI consulting practice

This background directly informs GeoTwin AI's entry point (manufacturing data quality) and its technology stack (Azure, Databricks, Power BI). It is presented here without exaggeration — see [`docs/pitch-deck.md#11-team`](docs/pitch-deck.md#11-team) for the same summary in pitch-deck context.

## Why SINGA

GeoTwin AI is at the stage where structured external support — mentorship, business validation, customer discovery, networking, pilot customer introductions, community, go-to-market guidance, and startup ecosystem access — has the highest leverage. The technical direction is reasonably well-defined; the business hypothesis is entirely unvalidated. That is exactly the gap this kind of program is designed to help close.

Full reasoning: [`docs/singa-application.md`](docs/singa-application.md)

## Contributing

Contributions, feedback, and — especially at this stage — **domain expertise and honest critique** are welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for how to report issues, suggest ideas, and (where relevant) contribute documentation or code.

This project follows a [Code of Conduct](CODE_OF_CONDUCT.md).

## License

Released under the [MIT License](LICENSE).

## Contact

- **Website:** [bivonix.com](https://bivonix.com)
- **Founder:** Ankit Parihar
- For security concerns, see [`SECURITY.md`](SECURITY.md#reporting-a-vulnerability)
- For contribution questions, see [`CONTRIBUTING.md`](CONTRIBUTING.md)

## Future Vision

If the manufacturing module validates the core hypothesis — that a domain-aware AI agent paired with a live geospatial/data model materially reduces the time to find and fix data quality issues — the same shared core extends module by module into climate, mobility, and infrastructure intelligence, each addressing a distinct buyer and data domain while sharing one platform.

That is the bet described throughout this repository. It has not yet been proven with real customers. This README, and every document it links to, will be updated as evidence comes in — that is the standard this project intends to hold itself to from day one.

---

<div align="center">

**[⬆ back to top](#geotwin-ai)**

</div>
