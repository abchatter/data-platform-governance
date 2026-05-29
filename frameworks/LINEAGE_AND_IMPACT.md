# Lineage & Impact Analysis

## Why Lineage Matters

When someone asks "can I change this table?" the answer depends on what's downstream. Without lineage:

- Changing a source column might silently break 15 views, 3 dashboards, and 2 AI agents
- Deprecating a table requires manual archaeology to find all consumers
- Debugging a wrong number requires tracing backward through an unknown dependency chain
- Regulatory audit asks "where does this number come from?" and you can't answer confidently

Lineage turns these from expensive investigations into instant lookups.

---

## Lineage Architecture

### What's Tracked

```
Object A (source)
     │
     │  DEPENDS_ON relationship
     ▼
Object B (derived)
     │
     │  DEPENDS_ON relationship
     ▼
Object C (consumption)
     │
     │  CONSUMED_BY relationship
     ▼
Consumer (dashboard, agent, API, report)
```

Every object has:
- **Upstream lineage** — What does this object read from? (sources)
- **Downstream lineage** — What reads from this object? (consumers)
- **Depth** — How many layers between source system and this object?

### Lineage Sources

| Source | What It Captures | Reliability |
|--------|-----------------|-------------|
| SQL parsing (CREATE VIEW AS SELECT) | Direct table/view references | High (deterministic) |
| ETL/ELT job definitions | Transformation dependencies | High (declared) |
| Query history (who queries what) | Runtime consumption patterns | Medium (behavioral) |
| Semantic view YAML (relationships) | Declared join paths | High (explicit) |
| Manual declaration | Ad-hoc dependencies not captured otherwise | Low (stale risk) |

---

## Impact Analysis: The "What Would Break?" Question

### Before Any Change

Before modifying any object, the impact assessment answers:

```
PROPOSED CHANGE: Rename column BUSINESS_AREA to ORG_LEVEL_2 in modeled view

DOWNSTREAM IMPACT:
├── 3 consumption views reference this column
│   ├── Semantic view (Finance agent) — would break agent queries
│   ├── Executive dashboard mart — would break Tableau extract
│   └── Self-service mart — would break ad-hoc queries
├── 1 AI agent has this column in verified queries
│   └── Would need VQR updates
└── ~45 saved queries from analysts reference this column name
    └── Would break saved worksheets

RISK ASSESSMENT: HIGH
RECOMMENDATION: Alias instead of rename (add new name, keep old as alias)
```

### Impact Categories

| Impact Level | Definition | Action Required |
|-------------|-----------|-----------------|
| **None** | No downstream dependencies | Change freely |
| **Low** | Downstream objects exist but are non-critical (sandbox, experimental) | Notify owners, proceed |
| **Medium** | Active consumption views depend on this; dashboards affected | Coordinate timing, notify consumers, allow grace period |
| **High** | AI agents, executive dashboards, or regulatory reports depend on this | Full change management: plan, communicate, test, deploy in sequence |
| **Critical** | Investor-grade reporting or SOX controls depend on this | Change review board approval required |

---

## Common Lineage Queries

### "What feeds this dashboard?"

Trace upstream from the dashboard's source view(s) → through modeled layer → to staging → to raw → to source system.

**Use case:** Dashboard shows wrong numbers. Lineage identifies which source system (and which ETL job) to investigate.

### "What would break if I drop this table?"

Trace downstream from the table → to all views, marts, agents, dashboards that reference it.

**Use case:** Decommissioning a source system. Lineage identifies every object that needs migration.

### "How stale is this number?"

Trace upstream to find the freshest refresh timestamp at each layer.

**Use case:** User asks "is this data current?" Lineage shows: source refreshed at 6am → staging at 6:15am → modeled at 6:30am → dashboard at 7am.

### "Who uses this data?"

Trace downstream consumers (both objects and people via query history).

**Use case:** Planning a breaking change. Lineage identifies who to notify.

---

## Lineage-Driven Governance Decisions

### Deprecation Assessment

Before deprecating an object:
1. Query downstream lineage
2. If downstream count = 0 → safe to deprecate immediately
3. If downstream count > 0 → notify all consumers, set grace period
4. If downstream includes AI agents or executive dashboards → full change management

### Promotion Decisions

Before promoting from staging → modeled:
- Check if a modeled version already exists (prevent duplicates)
- Check if existing consumers would benefit from the new version
- Identify whether the new object should replace or coexist

### Quality Investment Prioritization

Objects with the most downstream consumers deserve the highest quality investment:

```
Prioritize quality for objects where:
  downstream_consumer_count > threshold
  OR downstream_includes_AI_agent = true
  OR downstream_includes_executive_dashboard = true
```

This prevents over-investing in quality for objects nobody uses, while ensuring critical paths are rock-solid.

---

## Challenges

### Dynamic SQL (Unparseable)

Stored procedures with dynamic SQL (`EXECUTE IMMEDIATE`) create lineage that can't be statically parsed. Mitigation:
- Require dynamic SQL procedures to declare dependencies manually
- Log actually-executed SQL to detect runtime dependencies behaviorally
- Flag dynamic SQL objects for periodic human review

### Self-Service Queries (Ephemeral)

Analysts write ad-hoc queries that create implicit dependencies (saved worksheets, exported data). These aren't formal objects but represent real consumption:
- Track via query history (which objects are queried most)
- Use behavioral lineage to supplement declared lineage
- Consider high-traffic query patterns as signals for which objects need highest stability

### Cross-Platform Lineage

Data flows beyond the warehouse: to BI tools, to external APIs, to spreadsheets. Full lineage requires:
- BI tool integration (which dashboards query which objects)
- API gateway logs (which external consumers hit which endpoints)
- Accept that end-to-end lineage has gaps — focus on warehouse-internal lineage first

---

## The Payoff

With lineage in place:
- **Changes are safe** — you know the blast radius before you act
- **Debugging is fast** — trace from symptom to root cause in minutes, not days
- **Governance scales** — automated impact assessment replaces manual archaeology
- **AI is auditable** — any AI-generated answer can be traced back to source data
- **Deprecation is clean** — no "surprise" breakages weeks after a change
