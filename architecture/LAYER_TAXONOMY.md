# Layer Taxonomy

## The Four-Layer Model

Every object in the platform belongs to exactly one layer. Layer membership determines ownership, access patterns, quality expectations, and lifecycle rules.

---

## Raw Layer

**Purpose:** Immutable, full-fidelity replica of source system data.

| Property | Value |
|----------|-------|
| Ownership | Data engineering (platform team) |
| Transformation | None — exact copy of source |
| Access | Restricted — engineers and troubleshooting only |
| Retention | Indefinite (audit trail) |
| Update pattern | Append-only or full refresh (source-dependent) |
| Quality expectation | Completeness (all records arrive), timeliness (within SLA) |

**What belongs here:**
- Source system table replicas (ERP, HRIS, CRM, ATS)
- API response storage
- File ingestion landing zones

**What does NOT belong:**
- Anything with business logic applied
- Filtered or deduplicated data
- Renamed columns or retyped fields

**Why this matters:** The raw layer is your insurance policy. When a transformation is wrong, when a business rule changes, when you need to replay history — raw is the ground truth. Never transform in place.

---

## Staging Layer

**Purpose:** Cleansed, typed, and source-aligned data ready for modeling.

| Property | Value |
|----------|-------|
| Ownership | Data engineering (domain-aligned) |
| Transformation | Type casting, null handling, deduplication, basic cleansing |
| Access | Engineering teams + power users with justification |
| Retention | Current + configurable history |
| Update pattern | Incremental or full refresh |
| Quality expectation | Typed correctly, deduplicated, complete |

**What belongs here:**
- Typed and cleansed versions of raw tables
- Deduplicated records (with deduplication logic documented)
- Source-system-aligned grain (not yet conformed to enterprise model)

**What does NOT belong:**
- Business logic (calculations, categorizations, hierarchies)
- Cross-system joins
- Aggregations

**Staging vs Raw:** Raw is "what the source system gave us." Staging is "what the source system gave us, cleaned up enough to work with." The distinction matters because raw preserves source fidelity (for audit/replay), while staging makes data usable (for development).

---

## Modeled Layer

**Purpose:** Business logic applied, conformed dimensions, enterprise-grade data products.

| Property | Value |
|----------|-------|
| Ownership | Domain teams (Finance owns Finance models) |
| Transformation | Full business logic, hierarchy application, cross-system integration |
| Access | Broad read access within domain; cross-domain via governed grants |
| Retention | Versioned (changes tracked, previous logic preserved) |
| Update pattern | Orchestrated (dependencies managed) |
| Quality expectation | Accurate to business rules, complete, tested, documented |

**What belongs here:**
- Star schemas and dimensional models
- Conformed dimensions (cost center, GL account, profit center)
- Calculated metrics and KPIs
- Cross-system integrated views (e.g., headcount from HRIS + planning system)
- Business rule application (sign conventions, fiscal calendar, hierarchy mapping)

**What does NOT belong:**
- User-specific views
- Report-specific formatting
- AI-specific semantic definitions (those go in consumption)

**The key distinction:** Modeled layer is "business truth" — what the data means according to Finance's rules. It's the single source of truth that both dashboards and AI agents should reference.

---

## Consumption Layer

**Purpose:** Fit-for-purpose surfaces optimized for specific consumers (AI agents, dashboards, APIs, reports).

| Property | Value |
|----------|-------|
| Ownership | Product owners (semantic layer owner, dashboard owner, API owner) |
| Transformation | Format optimization, column curation, metadata enrichment |
| Access | Broadest — optimized for self-service discovery |
| Retention | Current (backed by modeled layer for history) |
| Update pattern | Derived from modeled layer (automatically refreshed) |
| Quality expectation | Accurate + usable + documented + discoverable |

**What belongs here:**
- Semantic views (for AI agents — ~40 columns, business logic encoded)
- Dashboard-specific aggregations (pre-computed for performance)
- API surfaces (specific column sets for downstream systems)
- Self-service marts (broader column sets for ad-hoc analysis)

**What does NOT belong:**
- Raw or staging data
- Unvalidated experimental views
- One-off extracts (those go to sandbox)

---

## Promotion Criteria

Moving objects "up" the stack requires meeting the destination layer's quality bar:

### Raw → Staging

- [ ] Data types defined and applied
- [ ] Null handling documented
- [ ] Deduplication logic specified (if applicable)
- [ ] Load pattern defined (incremental vs full)
- [ ] Source system SLA documented

### Staging → Modeled

- [ ] Business rules codified and documented
- [ ] Owner assigned (specific person, not a team)
- [ ] Column descriptions complete
- [ ] At least one consumer identified
- [ ] Tested against known-good values
- [ ] Freshness SLA defined

### Modeled → Consumption

- [ ] Purpose documented (who consumes this, for what)
- [ ] Column budget respected (no sprawl)
- [ ] Metadata enriched (descriptions, synonyms, sample values)
- [ ] Access pattern defined (which roles can see this)
- [ ] If AI-consumed: verified queries validated against source of truth
- [ ] If dashboard-consumed: performance tested at production scale

---

## Anti-Patterns

| Anti-Pattern | Why It's Harmful | Correct Approach |
|-------------|-----------------|-----------------|
| Business logic in staging | Can't reuse staging for different business interpretations | Apply logic in modeled layer only |
| Skipping modeled (raw → consumption) | No single source of truth; duplicated logic across consumers | Always model first, then derive consumption |
| "Everything in one layer" | No quality differentiation; no clear ownership | Enforce layer separation |
| Personal views in modeled layer | Ungoverned objects in a governed space | Personal views go to sandbox; promote to modeled when ready |
| Aggregations in modeled layer | Modeled should be at transactional grain | Aggregations belong in consumption |
