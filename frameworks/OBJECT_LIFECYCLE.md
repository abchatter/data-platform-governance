# Object Lifecycle Management

## The Proliferation Problem

Without lifecycle governance, data platforms grow like this:

```
Year 1: 50 objects (all intentional, all owned)
Year 2: 200 objects (some experimental views never cleaned up)
Year 3: 600 objects (abandoned experiments, duplicate approaches, "temporary" tables from 18 months ago)
Year 5: 1,200+ objects (nobody knows what half of them do or if they're still used)
```

The cost isn't storage — it's **cognitive overhead** and **trust erosion**. When users can't tell active from abandoned objects, they lose confidence in the platform. When AI agents discover stale objects, they may reference outdated data.

---

## Object States

Every object in the platform exists in one of five states:

```
EXPERIMENTAL → ACTIVE → DEPRECATED → ARCHIVED → DELETED
     │                      │
     └── (never promoted) ──┘ (straight to archived if never went active)
```

| State | Meaning | Discoverable | Queryable | Maintained |
|-------|---------|-------------|-----------|-----------|
| **Experimental** | In development/testing | Only to creator + team | Yes (sandbox) | By creator |
| **Active** | Production, governed, reliable | Yes (catalog) | Yes | By owner (SLA) |
| **Deprecated** | Being phased out; successor exists | Yes (with warning) | Yes (grace period) | Minimal |
| **Archived** | Historical reference only | Catalog only (not searchable) | Read-only | None |
| **Deleted** | Removed from platform | No | No | N/A |

---

## Naming Conventions

Consistent naming makes objects self-documenting:

### Pattern

```
<LAYER>_<DOMAIN>_<OBJECT_TYPE>_<PURPOSE>

Layer prefixes:
  RAW_     → raw layer
  STG_     → staging layer
  (none)   → modeled layer (default, no prefix needed)
  SV_      → semantic view (consumption, AI-optimized)
  RPT_     → report/dashboard consumption
  TMP_     → temporary (auto-deleted after 7 days)
  SBX_     → sandbox (personal, not governed)
```

### Examples

```
RAW_FINANCE_GL_TRANSACTIONS          → Raw GL data from ERP
STG_FINANCE_GL_TRANSACTIONS          → Staged, typed, deduped GL
VW_GL_TRANSACTION_DETAILS            → Modeled GL view with business logic
SV_FACT_GL                           → Semantic view for AI consumption
RPT_GL_MONTHLY_VARIANCE              → Dashboard-specific aggregation
TMP_AMARC_GL_EXPLORATION_20260501    → Temporary analysis (auto-expires)
```

### Why Naming Matters for Governance

- **Discoverability** — Users can find objects by pattern without a catalog
- **Ownership inference** — Layer prefix + domain indicates responsible team
- **Automated cleanup** — `TMP_` objects with dates can be auto-archived
- **AI safety** — Agents can be instructed to only query `SV_` or `VW_` prefixed objects

---

## Promotion Path

### Experimental → Active

An object moves from sandbox/experimental to governed production when:

- [ ] **Owner assigned** — A specific person (not a team) is accountable
- [ ] **Purpose documented** — What is this, who uses it, why does it exist
- [ ] **Column descriptions complete** — Every column has a human-readable description
- [ ] **Quality validated** — Tested against known values; freshness SLA defined
- [ ] **Naming convention followed** — Object name follows the standard pattern
- [ ] **Dependencies declared** — What does this object depend on? (lineage)
- [ ] **Consumer identified** — At least one active consumer (dashboard, agent, team)

### Active → Deprecated

An object enters deprecation when:
- A successor object exists (newer, better, more complete)
- The business process it supports has changed
- The source system is being decommissioned

**Deprecation protocol:**
1. Mark as deprecated in catalog (with successor link)
2. Notify known consumers (automated alert)
3. Set grace period (typically 30-90 days)
4. During grace period: object still works but shows deprecation warning
5. After grace period: move to archived

### Deprecated → Archived

After the grace period:
- Object is renamed with `_ARCHIVED_` suffix
- Access restricted to read-only for investigation purposes
- Excluded from search/discovery
- No maintenance obligation

### Archived → Deleted

After retention period (typically 1 year for archived objects):
- Object is dropped
- Metadata retained in catalog for lineage history
- No recovery possible (raw layer preserves source data if needed)

---

## Automated Enforcement

### Temporary Object Cleanup

Objects prefixed with `TMP_` or in sandbox schemas are automatically cleaned:

| Pattern | Auto-Archive After |
|---------|-------------------|
| `TMP_*` with date suffix | 7 days after date in name |
| `TMP_*` without date | 30 days after creation |
| Sandbox objects not queried | 90 days of inactivity |

### Orphan Detection

Weekly automated scan identifies objects with:
- No documented owner
- No queries in 90+ days
- No downstream dependencies

These are flagged for review — either document/assign ownership, or begin deprecation.

### Naming Convention Enforcement

New objects in governed schemas are validated against naming patterns. Objects that don't conform are:
- Allowed in sandbox (no restriction)
- Flagged with a warning in staging/modeled (grace period to rename)
- Blocked in consumption layer (must follow pattern for AI safety)

---

## Metrics

| Metric | Target | Why |
|--------|--------|-----|
| % of objects with owner | >95% | Accountability |
| % of objects with descriptions | >90% | Discoverability + AI readiness |
| Orphan object count | Trending down | Platform hygiene |
| Mean time from experimental to active | Tracked (not targeted) | Process visibility |
| Deprecated objects past grace period | 0 | Cleanup discipline |
| TMP objects older than policy | 0 | Automated enforcement working |
