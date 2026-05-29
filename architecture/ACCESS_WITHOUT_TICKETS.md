# Access Without Tickets: Role-Based Security Architecture

## The Problem

The default enterprise data access model:

```
User needs data → Files IT ticket → IT reviews → IT grants access → 3-7 days later
```

At 500+ finance users and 1,200+ objects, this model breaks down:
- **Ticket volume** overwhelms IT (hundreds of access requests monthly)
- **Wait time** frustrates users (they need data now, not next week)
- **Ticket debt** accumulates (access is rarely revoked when no longer needed)
- **Shadow workarounds** emerge (users share credentials or export data to bypass controls)
- **No audit trail** on the workarounds (worse security than proper access would provide)

---

## The Design: Role-Based Inheritance

Instead of granting access per-user-per-object, the system uses hierarchical roles:

```
┌───────────────────────────────────────────────┐
│  FUNCTIONAL ROLE (assigned once per user)       │
│  e.g., "Finance Analyst", "FP&A Manager"       │
└──────────────────────┬────────────────────────┘
                       │ inherits
┌──────────────────────▼────────────────────────┐
│  DOMAIN ROLE (layer + domain combination)      │
│  e.g., "Finance Modeled Read", "HC Read"       │
└──────────────────────┬────────────────────────┘
                       │ grants access to
┌──────────────────────▼────────────────────────┐
│  OBJECTS (all objects in that layer + domain)   │
│  All modeled-layer Finance objects              │
└───────────────────────────────────────────────┘
```

### How It Works

1. **User joins a team** → Manager assigns functional role
2. **Functional role** maps to 1-N domain roles (pre-defined by governance council)
3. **Domain roles** grant read access to all objects in their scope
4. **No per-object grants needed** for standard patterns

### Example

```
New FP&A Analyst joins:
  → Assigned role: "Finance Analyst"
  → Inherits: Finance Modeled Read, Finance Consumption Read
  → Can now access: All modeled finance views + all consumption marts
  → Cannot access: Raw layer, staging layer, cross-domain data (HR, Commercial)
  → Zero tickets filed
```

---

## Role Hierarchy

```
Platform Admin (full access — 2-3 people)
│
├── Domain Admin (full access within domain — team leads)
│   ├── Domain Power User (read all layers within domain — senior analysts)
│   └── Domain Reader (modeled + consumption only — standard analysts)
│
├── Cross-Domain Reader (modeled + consumption across domains — executives, BI team)
│
└── Sandbox User (personal schema only — anyone experimenting)
```

### Access Matrix

| Role | Raw | Staging | Modeled | Consumption | Sandbox |
|------|-----|---------|---------|-------------|---------|
| Platform Admin | R/W | R/W | R/W | R/W | R/W |
| Domain Admin | R | R/W | R/W | R/W | R/W |
| Domain Power User | R | R | R | R | R/W |
| Domain Reader | - | - | R | R | R/W |
| Cross-Domain Reader | - | - | R* | R* | R/W |
| Sandbox User | - | - | - | - | R/W |

*R\* = read access across multiple domains (not just home domain)*

---

## Eliminating the Ticket Queue

The key insight: **95% of access requests fall into standard patterns.** Only 5% are genuinely exceptional.

### Standard Patterns (Zero-Ticket)

| Scenario | Resolution |
|----------|-----------|
| New team member needs Finance data | Manager assigns functional role → access flows automatically |
| Analyst needs a specific consumption mart | Already accessible via domain reader role |
| Manager needs cross-domain view | Cross-domain reader role (assigned by governance council) |
| User wants to experiment | Sandbox schema is auto-provisioned per user |

### Exception Patterns (Ticket Required)

| Scenario | Why It Needs Review |
|----------|-------------------|
| Access to raw layer (source system data) | Sensitivity — contains unmasked PII, system internals |
| Cross-domain write access | Risk — could modify another team's objects |
| Service account / automation access | Security — non-human access patterns need review |
| Elevated access for audit/compliance | Regulatory — must be documented and time-bounded |

By handling 95% automatically, the IT queue shrinks to only genuinely exceptional requests — each of which actually deserves human review.

---

## Lifecycle Management

Access doesn't just need to be granted — it needs to be **revoked** when no longer needed:

### Automatic Revocation Triggers

| Trigger | Action |
|---------|--------|
| User leaves the company | All roles revoked (synced from HR system) |
| User changes teams | Old functional role removed, new role assigned |
| Time-bounded access expires | Elevated grants auto-revoke after defined period |
| Role unused for 90 days | Flagged for review (may indicate role over-provisioning) |

### Quarterly Access Reviews

Every quarter, domain admins review:
- Which users have access to their domain?
- Are there users who haven't queried in 90+ days? (Potential over-provisioning)
- Are there roles that no longer align with team structure?

---

## Why This Works Better Than Per-Object Grants

| Dimension | Per-Object Grants | Role-Based Inheritance |
|-----------|------------------|----------------------|
| New user onboarding | 10+ tickets for different objects | 1 role assignment |
| Object added to platform | Must grant to each relevant user | Automatically accessible to anyone with the domain role |
| User leaves | Must identify and revoke all individual grants | Revoke role = all access removed |
| Audit | Reconstruct access by scanning every object's grants | Query role membership (single source of truth) |
| Scale | O(users × objects) grants | O(users × roles) assignments |
| Drift | Individual grants accumulate, never cleaned | Role membership is actively managed |

---

## Implementation Notes

### Role Naming Convention

```
<DOMAIN>_<LAYER>_<ACCESS_LEVEL>

Examples:
  FINANCE_MODELED_READ
  FINANCE_CONSUMPTION_READ
  HEADCOUNT_ALL_ADMIN
  CROSS_DOMAIN_MODELED_READ
```

Consistent naming makes it possible to:
- Programmatically audit access (parse role names)
- Self-serve role discovery (users can find relevant roles by pattern)
- Automate role assignment based on HR data (team → role mapping table)

### No Admin-Level Dependency

The entire role hierarchy operates without requiring the platform's highest admin role. Domain admins can manage their own domain. This is critical because:
- Admin access is restricted to 2-3 people (security)
- Daily provisioning can't depend on those 2-3 people being available
- Domain teams should be self-governing within their scope

---

## Results

- **Zero-ticket provisioning** for 95% of access patterns
- **500+ users** served without dedicated access management staff
- **Same-day access** for new team members (down from 3-7 day ticket queue)
- **Clean revocation** — no "ghost access" accumulating over time
- **Audit-ready** — role membership is the single source of truth for "who can see what"
- **Still in production** — the architecture I designed years ago is still serving the organization today
