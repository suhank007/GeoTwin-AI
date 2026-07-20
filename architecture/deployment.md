# Deployment Architecture

[← Back to README](../README.md) · [← All Architecture Docs](../README.md#architecture) · [← Data Flow](data-flow.md)

> [!IMPORTANT]
> **No production deployment exists today.** This document describes the intended deployment topology for when a real deployment is built — it is a design, not a running system.

## Table of Contents

- [Deployment Topology](#deployment-topology)
- [Environments](#environments)
- [CI/CD Pipeline](#cicd-pipeline)
- [Deployment Principles](#deployment-principles)

## Deployment Topology

```mermaid
graph TB
    subgraph Internet
        Users[Users]
    end

    subgraph Azure["Microsoft Azure"]
        subgraph Edge["Edge / CDN"]
            CDN[Static Asset CDN]
        end

        subgraph Compute["Compute"]
            WebApp[Web Application Service]
            APIService[API Service]
            AgentService[Agent Orchestration Service]
        end

        subgraph DataTier["Data Tier"]
            Databricks[Databricks Workspace]
            PostgresDB[(Managed PostgreSQL + PostGIS)]
            GraphDB[(Graph Database)]
        end

        subgraph Identity["Identity & Secrets"]
            AAD[Azure AD / Identity]
            KeyVault[Key Vault]
        end
    end

    subgraph ExternalServices["External Services"]
        LLMProvider[LLM Provider API]
        SourceAPIs[Third-Party Data APIs]
    end

    Users --> CDN
    Users --> WebApp
    WebApp --> APIService
    APIService --> AgentService
    AgentService --> LLMProvider
    APIService --> PostgresDB
    APIService --> GraphDB
    AgentService --> Databricks
    Databricks --> SourceAPIs
    APIService --> KeyVault
    WebApp --> AAD
```

## Environments

| Environment | Purpose | Status |
|---|---|---|
| **Local development** | Founder's local machine, synthetic data only | Active |
| **Staging** | Pre-production validation environment | Planned, not built |
| **Production** | Live customer-facing environment | Not built — no customers to serve yet |

## CI/CD Pipeline

```mermaid
flowchart LR
    Commit[Code Commit] --> Lint[Lint & Type Check]
    Lint --> Test[Automated Tests]
    Test --> Build[Build Artifacts]
    Build --> StagingDeploy[Deploy to Staging]
    StagingDeploy --> Manual{Manual Review}
    Manual -->|Approved| ProdDeploy[Deploy to Production]
    Manual -->|Rejected| Commit
```

Planned via GitHub Actions (see [`docs/technology-stack.md`](../docs/technology-stack.md#devops--tooling)) — not yet implemented, since there is no staging or production environment to deploy to.

## Deployment Principles

Commitments for when real deployment infrastructure is built, not descriptions of what exists:

- **No secrets in source control** — managed via Azure Key Vault, consistent with [`SECURITY.md`](../SECURITY.md).
- **Least-privilege service identities** — each service authenticates with only the permissions it needs.
- **Infrastructure as Code** — deployment infrastructure will be defined in code (Terraform or Azure-native IaC) for reproducibility, not manually configured.
- **No real customer data outside production** — staging and local environments will use synthetic or anonymized data only.

---

[← Back to README](../README.md) · [← Data Flow](data-flow.md) · [Back to Technical Architecture](../docs/technical-architecture.md)
