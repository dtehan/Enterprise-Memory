# MVP Scoping Model

Memories don't live in a single hierarchy. They exist across multiple dimensions simultaneously. The full architecture defines seven scoping dimensions covering organizational, collaborative, domain, temporal, entity, data product, and boundary concerns (see [concepts/1-platform-overview.md](../../concepts/1-platform-overview.md) for the complete model). The MVP scoping model reduces this to four dimensions that cover the essential retrieval, discovery, and governance needs from day one.

---

## The Four MVP Dimensions

```
Scoping Dimensions (MVP):
+-- Organizational:  Enterprise > Business Unit > Team
+-- Domain:          Sales, Support, Finance, Engineering, ...
+-- Temporal:        Created date, last reinforced, active/retired status
+-- Data Product:    dp:loyalty, dp:customer-360, dp:fraud-detection, ...
```

### 1. Organizational

Where in the org does this memory apply?

| Scope Level | Tag Example | Meaning |
|-------------|-------------|---------|
| Enterprise | `org:enterprise` | Applies across the entire organization |
| Business Unit | `org:bu-apac` | Applies to a specific business unit |
| Team | `org:team-apac-analytics` | Applies to a specific team |

A memory can carry multiple organizational tags. An enterprise-wide memory and a BU-specific memory can coexist -- the scoping model does not force a single level.

### 2. Domain

What business domain is this memory about?

Domain tags use the `domain:` prefix: `domain:sales`, `domain:finance`, `domain:customer-analytics`, `domain:marketing`, `domain:support`, `domain:engineering`.

A memory frequently spans multiple domains. A procurement process that affects both sales and finance carries both `domain:sales` and `domain:finance`.

### 3. Temporal

When is this memory relevant?

Temporal scoping is handled through fields on the memory record rather than separate tags:

| Field | Purpose |
|-------|---------|
| `created_at` | When the memory was first created. Immutable. |
| `last_reinforced_at` | When the memory was last independently reinforced. |
| `validation_status` | Includes `active` and `retired` states that govern temporal relevance. |

A memory's temporal relevance is determined by the combination of these fields. A memory created two years ago but reinforced last week is more temporally relevant than one created last month with no reinforcement.

### 4. Data Product

Which Activity data products does this memory reference?

Data product tags use the `dp:` prefix: `dp:loyalty`, `dp:customer-360`, `dp:fraud-detection`.

When a memory references a data product, it becomes discoverable by anyone working with that data product. This is the primary mechanism for connecting Activity-layer knowledge to Process and Intent memories.

---

## Scope Tags

Each memory carries scope tags as key-value pairs in the `scope_tags` field on the memory record. A memory can have multiple tags per dimension.

```json
{
  "scope_tags": {
    "org": ["enterprise"],
    "domain": ["sales", "finance"],
    "dp": ["customer-360"]
  }
}
```

Entity references are not a scoping dimension in MVP. Instead, the memory record carries an `entity_refs` field for direct entity pointers (e.g., `customer:acme-corp`, `region:apac`). This is simpler than a full Entity scoping dimension and sufficient for MVP retrieval needs.

---

## Examples

### Example 1: Acme Corp APAC Invoicing

> **Memory**: "Acme Corp's APAC procurement requires local entity invoicing"

| Dimension | Tags | Rationale |
|-----------|------|-----------|
| Organizational | `org:enterprise` | Affects any team dealing with Acme APAC |
| Domain | `domain:sales`, `domain:finance` | Relevant to both revenue and invoicing teams |
| Temporal | `created_at: 2026-01-15`, `last_reinforced_at: 2026-03-20`, status: `confirmed` | Confirmed in Q1 2026, reinforced in Q1 |
| Data Product | -- | No specific data product reference |

Entity references (outside scoping): `entity_refs: ["customer:acme-corp", "region:apac"]`

A support engineer working with Acme Corp in APAC would discover this memory through the combination of entity ref matching (`customer:acme-corp`) and domain overlap (`domain:sales` or `domain:finance`).

### Example 2: APAC Analytics Churn Prediction

> **Collaboration**: "APAC analytics team building churn prediction model"

| Dimension | Tags | Rationale |
|-----------|------|-----------|
| Organizational | `org:bu-apac` | Owned by the APAC business unit |
| Domain | `domain:customer-analytics`, `domain:marketing` | Spans analytics and marketing domains |
| Temporal | `created_at: 2026-02-01`, `last_reinforced_at: 2026-02-01`, status: `active` | Started Feb 2026, expected Q2 completion |
| Data Product | `dp:loyalty`, `dp:customer-360` | Built on top of these two data products |

Anyone working with `dp:loyalty` or `dp:customer-360` can discover this initiative, enabling agents to detect convergence and suggest collaboration opportunities.

---

## Scoping Principles

**Reference-based, not embedded.** Memories reference entities by pointer (`customer:acme-corp`), not by hardcoded name. When Acme Corp rebrands to Acme Global, the reference updates in one place, not in every memory.

**Multi-dimensional tagging enables discovery.** A support engineer working with Acme Corp in APAC sees memories relevant to that customer, that region, and the support domain -- regardless of which team originally created the memory. Discovery works across dimensions, not within a single hierarchy.

**Scopes change over time.** Teams reorganize, projects end, business units merge. The scoping model handles these transitions gracefully -- memories don't disappear when the org chart changes. A memory tagged `org:bu-apac` remains retrievable even if APAC merges into a broader unit; the old tag is preserved and a new tag is added.

**Privacy and access control overlay scoping.** Scope tags determine *relevance*; access control determines *visibility*. A memory tagged `domain:finance` and `org:enterprise` is relevant to everyone but may only be visible to finance-authorized users. Scoping and access control are independent layers.

---

## What's Deferred

The full scoping model defines three additional dimensions that are not needed for MVP. Each is deferred with a specific rationale and a simpler MVP alternative where applicable.

| Deferred Dimension | MVP Alternative | Why Deferred |
|--------------------|-----------------|--------------|
| **Entity** | `entity_refs` field on the memory record (e.g., `["customer:acme-corp", "region:apac"]`) | Direct entity references are simpler than a full scoping dimension. MVP memories reference entities by pointer; a dedicated Entity dimension adds indexing and lifecycle management overhead that isn't needed until entity volume and complexity warrant it. |
| **Collaborative** | No replacement needed | `collab:initiative-name` tagging is deferred until Collaboration volume warrants dedicated scoping. MVP Collaboration memories use organizational and domain tags for discovery, which is sufficient at early scale. |
| **Boundary** | No replacement needed | Internal/external boundary roles with security classification floors are deferred until the inter-enterprise protocol is built. MVP operates within a single enterprise boundary. External-facing memories use access control rather than boundary-role scoping. |

The Boundary dimension also defers **default security floors per boundary role** (e.g., `corporate` memories defaulting to elevated classification). MVP uses explicit security classification on each memory rather than inherited floors from boundary roles.

---

## When to Expand

The four MVP dimensions are sufficient for single-enterprise operation at moderate scale. Three signals indicate when to expand:

**Add Boundary dimension** when inter-enterprise sharing requires boundary roles. Once the platform shares memories with partners, customers, or suppliers, the boundary role (`customer`, `partner`, `supplier`, `regulator`) determines which protocols apply and what default security classification floor is appropriate. This is a prerequisite for the inter-enterprise protocol described in the full architecture.

**Add Entity dimension** when entity management needs its own scoping dimension beyond simple refs. The trigger is when entity lifecycle events (merges, renames, retirements) become frequent enough that managing them through `entity_refs` alone creates maintenance burden. A full Entity dimension adds indexing, lifecycle tracking, and entity-scoped queries as first-class operations.

**Add Collaborative dimension** when Collaboration becomes rich enough to need dedicated scoping. The trigger is when cross-functional initiatives, project teams, and partnership groups generate enough Collaboration memories that organizational and domain tags alone cannot distinguish them. At that point, `collab:initiative-name` tagging becomes necessary for discovery and filtering.
