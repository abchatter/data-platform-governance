# Data Platform Governance

**A governance architecture for managing 1,200+ database objects across a multi-layer data platform — enabling self-service access, AI readiness, and 99.9% master data accuracy without IT ticketing overhead.**

This is the foundation story. Before you can deploy AI agents over financial data, before you can build RAG applications or automate operational workflows, you need a data platform that's trustworthy, navigable, and governed. This repo documents how I designed that platform for a large-cap company's Finance organization.

---

## The Problem

Enterprise data platforms grow organically. What starts as "a few tables in a warehouse" becomes:

- **1,200+ objects** — raw landing tables, staging views, modeled marts, semantic layers, consumption views, and one-off extracts nobody remembers creating
- **No clear ownership** — "Who owns this view?" requires archaeology through Slack messages and old emails
- **Access as a bottleneck** — Every new user files an IT ticket, waits days for provisioning, and still can't find what they need
- **Shadow infrastructure** — Analysts build personal views that become team dependencies without governance
- **AI can't trust the data** — LLMs pointed at an ungoverned landscape produce confident garbage

The cost of ungoverned data isn't visible until something breaks: a wrong number reaches the CFO, an AI agent hallucinates because the source view was stale, or a regulatory audit finds no lineage documentation.

---

## The Architecture: Layered Platform with Governed Promotion

```
┌─────────────────────────────────────────────────────────────────┐
│  CONSUMPTION LAYER                                               │
│  AI agents · Dashboards · Self-service analytics                 │
│  Semantic views · Curated marts · Governed APIs                  │
└──────────────────────────────┬──────────────────────────────────┘
                               │ Promotion gate (quality + review)
┌──────────────────────────────▼──────────────────────────────────┐
│  MODELED LAYER                                                   │
│  Business logic applied · Conformed dimensions · Star schemas    │
│  Owned by domain teams · Documented · Tested                     │
└──────────────────────────────┬──────────────────────────────────┘
                               │ Transformation (ELT)
┌──────────────────────────────▼──────────────────────────────────┐
│  STAGING LAYER                                                   │
│  Cleansed · Typed · Deduplicated · Source-system aligned         │
│  1:1 with source tables · Minimal business logic                 │
└──────────────────────────────┬──────────────────────────────────┘
                               │ Ingestion (ETL/ELT)
┌──────────────────────────────▼──────────────────────────────────┐
│  RAW LAYER                                                       │
│  Source system replicas · Full fidelity · Append-only            │
│  No transformations · Immutable audit record                     │
└─────────────────────────────────────────────────────────────────┘
```

Each layer has:
- **Clear ownership** (who's responsible)
- **Defined purpose** (what belongs here vs. the next layer)
- **Quality gates** (what must be true before promoting upward)
- **Access patterns** (who can read, who can write)

---

## Key Design Principles

### 1. Data as a Product

Each domain (GL, Headcount, Installed Base, etc.) treats its data objects as **products** with:
- An owner (accountable person)
- Consumers (who uses it)
- A contract (what it guarantees: freshness, completeness, accuracy)
- A lifecycle (creation → active → deprecated → archived)

### 2. Self-Service Without Chaos

Access provisioning uses **role-based inheritance** instead of per-object grants:
- Users receive a role based on their function
- Roles map to layer + domain access
- No IT tickets required for standard access patterns
- Elevated access (raw layer, cross-domain) requires justification

### 3. AI Readiness as a Layer Property

The consumption layer is explicitly designed for AI consumption:
- Objects are semantically described (column descriptions, business glossary alignment)
- Business rules are codified (not just documented)
- Lineage is traceable (any AI output can be traced to source)
- Freshness SLAs are defined and monitored

### 4. Governance Scales with Risk

Not every object needs the same governance rigor:

| Object Type | Governance Level | Review Required |
|------------|-----------------|-----------------|
| Personal/sandbox views | Self-service, no review | No |
| Team-level analytical views | Peer review | Lightweight |
| Cross-functional marts | Domain owner approval | Standard |
| Executive/regulatory reporting | Full review + testing | Rigorous |
| AI-consumed semantic views | Accuracy validation + regression | Highest |

---

## Deep-Dives

| Document | What You'll Learn |
|----------|-------------------|
| [Layer Taxonomy](architecture/LAYER_TAXONOMY.md) | How each layer is defined, what belongs where, promotion criteria |
| [Access Without Tickets](architecture/ACCESS_WITHOUT_TICKETS.md) | Role-based security architecture that eliminated IT provisioning |
| [MDM & Data Quality](frameworks/MDM_ACCURACY.md) | How to achieve and sustain 99.9% accuracy on master data |
| [Object Lifecycle](frameworks/OBJECT_LIFECYCLE.md) | Naming conventions, promotion paths, deprecation process |
| [Lineage & Impact Analysis](frameworks/LINEAGE_AND_IMPACT.md) | Dependency management, change impact assessment |

---

## Results

- **1,200+ objects** governed across raw → modeled → semantic → consumption layers
- **500+ finance users** self-provisioned without IT tickets
- **99.9% accuracy** sustained on master data (60,000+ attributes)
- **Zero-ticket access** for standard patterns — role assignment handles 95% of provisioning
- **AI-ready data layer** — semantic views built on this foundation power multiple AI agents
- **Regulatory-grade lineage** — any number can be traced from dashboard back to source system

---

## Why This Matters for AI

Every AI project I've built (semantic layers, RAG, automation) succeeded because the **data foundation was already trustworthy**:

| AI Capability | Data Foundation Requirement |
|--------------|---------------------------|
| Text-to-SQL agents | Semantically described, accurately typed, well-named objects |
| RAG over documents | Governed document stores with sensitivity classification |
| Automated triage | Clean source-of-truth tables with reliable change detection |
| Any AI application | Lineage (for trust), quality (for accuracy), access control (for governance) |

The data platform isn't a prerequisite you rush through to get to AI. **It IS the AI strategy** — just the layer below the model.

---

## About

I'm [Amar Chatterjee](https://www.linkedin.com/in/amarchatterjee/) — I built and govern this data platform as part of leading Finance Data, Analytics & AI at a large-cap company. I chair the Finance Data Governance Council and serve as MDM Product Manager for critical business entities. This repo documents the architectural thinking behind a data platform designed to be both self-service AND AI-ready.

---

## License

MIT — see [LICENSE](LICENSE) for details.
