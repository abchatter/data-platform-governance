# Master Data Management: Achieving 99.9% Accuracy

## What Is MDM in This Context?

Master Data Management for a critical business entity — in this case, a product fleet with 60,000+ attributes across thousands of active records. Each record represents an installed system at a customer site, with attributes spanning:

- Product configuration (model, serial number, console type)
- Customer relationship (hospital, health system, account ID)
- Geography (region, country, territory)
- Contract terms (lease type, start/end dates, pricing model)
- Lifecycle status (active, returned, upgraded, transferred)

When this data is wrong, downstream consequences are real:
- Revenue attribution errors (wrong customer/region credited)
- Forecasting inaccuracy (fleet composition drives projections)
- Investor reporting risk (installed base is a public KPI)
- AI agent failures (agents querying fleet data return wrong answers)

---

## The Framework: Four Pillars of Accuracy

### Pillar 1: Authoritative Source Definition

Every attribute has exactly ONE authoritative source:

| Attribute Category | Source System | Rationale |
|-------------------|--------------|-----------|
| Product configuration | ERP (manufacturing) | Where the product was built and configured |
| Customer relationship | CRM | Where the commercial relationship is managed |
| Geography | CRM + MDM enrichment | CRM provides account location; MDM standardizes |
| Contract terms | Contract management system | Where the deal was documented |
| Lifecycle status | Custom MDM workflow | Cross-system reconciliation determines truth |

**Why this matters:** When two systems disagree (ERP says model X, CRM says model Y), there's a pre-defined winner. No debate, no escalation — the authoritative source is the answer.

### Pillar 2: Automated Validation

Continuous validation rules run against the master data:

| Rule Type | Example | Frequency |
|-----------|---------|-----------|
| Completeness | Every active record has a customer ID | Daily |
| Referential integrity | Every customer ID exists in CRM | Daily |
| Cross-system consistency | Serial number matches across ERP and CRM | Daily |
| Business logic | Active systems must have valid contract dates | Daily |
| Temporal consistency | Status transitions follow allowed paths (can't go Active → Active) | On update |
| Range checks | Attribute values within expected bounds | On update |

Violations are surfaced in a daily quality report with severity classification:
- **Critical** — affects reporting accuracy or downstream AI (immediate investigation)
- **Warning** — potential issue, may self-resolve (24-hour monitoring window)
- **Informational** — data pattern anomaly (weekly review)

### Pillar 3: Reconciliation Cadence

Master data doesn't stay accurate passively. Active reconciliation maintains quality:

| Reconciliation | Frequency | What It Catches |
|---------------|-----------|-----------------|
| Source system sync validation | Daily | ETL failures, delayed syncs |
| Cross-system attribute comparison | Weekly | Drift between systems (CRM updated but MDM not) |
| Business process validation | Monthly | New systems added without proper onboarding |
| Full attribute audit | Quarterly | Accumulated minor discrepancies |
| Customer/partner-reported corrections | Ad-hoc | Ground truth from people who know the physical reality |

### Pillar 4: Change Management

Changes to master data are governed:

```
Change Requested
     │
     ▼
┌─────────────────────────────┐
│  Validation                  │
│  • Does the new value pass   │
│    all validation rules?     │
│  • Is the source authoritative? │
└──────────┬──────────────────┘
           │ Pass
           ▼
┌─────────────────────────────┐
│  Impact Assessment           │
│  • What downstream objects   │
│    reference this attribute? │
│  • Which reports/dashboards  │
│    would be affected?        │
└──────────┬──────────────────┘
           │
           ▼
┌─────────────────────────────┐
│  Apply + Audit               │
│  • Change applied            │
│  • Previous value logged     │
│  • Downstream refresh triggered │
└─────────────────────────────┘
```

---

## Measuring Accuracy

### The 99.9% Metric

```
Accuracy = (Total attributes - Attributes with validated errors) / Total attributes
```

At 60,000+ attributes:
- 99.9% accuracy = ~60 or fewer errors at any given time
- 99.0% accuracy = ~600 errors (unacceptable for investor-grade reporting)
- 99.9% is maintained, not achieved once — it requires continuous validation

### Accuracy by Attribute Category

Not all attributes are equally hard to keep accurate:

| Category | Typical Accuracy | Challenge |
|----------|-----------------|-----------|
| Product config (static) | 99.99% | Rarely changes after manufacturing |
| Customer relationship | 99.8% | M&A, rebranding, consolidation |
| Geography | 99.9% | Territory realignment, new sites |
| Contract terms | 99.7% | Amendments, extensions, renewals |
| Lifecycle status | 99.9% | Multi-system reconciliation |

The lowest-accuracy categories get the highest validation investment.

---

## What Makes MDM Hard (Not What You'd Expect)

### It's Not a Technical Problem

The database operations are trivial. What makes 99.9% hard:

1. **Source system disagreement** — Two systems updated at different times create temporary conflicts. Which is right *right now*?

2. **Business process gaps** — A system is physically moved to a new hospital but the CRM update is delayed by 3 weeks. During those 3 weeks, geography data is "wrong."

3. **Organizational change** — Territory realignment means 500 records need re-mapping simultaneously. Partial updates create inconsistency.

4. **Human error at source** — A field rep enters the wrong account ID in CRM. It's now "authoritative" and wrong. Detection depends on cross-system validation.

5. **M&A events** — Customer A acquires Customer B. Hundreds of records need their customer relationship updated, but the legal entity mapping isn't clean.

### The Solution Is Process, Not Technology

Technology (validation rules, automated reconciliation, audit trails) catches ~90% of issues automatically. The remaining 10% requires:
- Defined escalation paths
- Domain expert review
- Business process alignment with source system teams
- Regular reconciliation cadence (not just hope it stays accurate)

---

## Why MDM Enables AI

Master data quality is a prerequisite for trustworthy AI:

| AI Use Case | MDM Dependency |
|------------|----------------|
| "How many active systems are installed?" | Lifecycle status must be accurate |
| "What's revenue by region?" | Geography mapping must be current |
| "Show me placements at [Hospital System]" | Customer relationship must be correct |
| "What's the lease vs purchase mix?" | Contract terms must be complete |

An AI agent querying fleet data with 99.0% master data accuracy will confidently return wrong answers ~1% of the time. At enterprise query volumes, that's dozens of wrong answers per day — enough to destroy trust.

99.9% doesn't eliminate errors, but it makes them rare enough that users maintain trust in the system.
