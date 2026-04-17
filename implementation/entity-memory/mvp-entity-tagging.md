# MVP Entity Tagging

> Concept doc: [concepts/1-platform-overview.md](../../concepts/1-platform-overview.md)
> Full design: [archive/original/1. platform-overview.md](../../archive/original/1.%20platform-overview.md) Section 5b

---

## Overview

The full entity memory design includes three origin types (entity_specific, cohort_derived, population_derived), population promotion events, entity contribution count tracking, and selective entity removal from cohort memories. MVP implements the foundation: entity reference tagging and right-to-forget based on those tags.

---

## Entity Refs

Every memory that references a specific entity (customer, partner, supplier, region) includes an `entity_refs` field -- a list of typed entity identifiers.

```json
{
  "entity_refs": [
    "customer:acme-corp",
    "partner:databricks",
    "region:apac"
  ]
}
```

### Format

Entity refs use a typed format: `{type}:{identifier}`.

| Type | Examples |
|------|----------|
| `customer` | `customer:acme-corp`, `customer:globex-inc` |
| `partner` | `partner:databricks`, `partner:snowflake` |
| `supplier` | `supplier:aws`, `supplier:azure` |
| `region` | `region:apac`, `region:emea` |
| `product` | `product:vantagecloud`, `product:clearscape` |

The type prefix enables scoped queries: "find all memories about customer:acme-corp" or "find all memories tagged with any customer entity."

### When Entity Refs Are Required

Entity refs are required at write time when the memory's content is about or derived from a specific entity interaction. This is enforced by the consolidation agent at write time.

Examples where entity refs are required:
- "Acme Corp's APAC procurement requires local entity invoicing" -> `customer:acme-corp`, `region:apac`
- "Databricks integration SLA was missed in Q1" -> `partner:databricks`
- A memory derived from analyzing a specific customer's transaction history

Examples where entity refs are not required:
- "Close-the-books process takes 4.2 days on average" (general process observation, not entity-specific)
- "Self-service resolution rate improved 12% this quarter" (population-level metric)

### Reference-Based, Not Embedded

Entity refs use identifiers, not names. When Acme Corp rebrands to Acme Global, the identifier mapping updates in one place, not in every memory. Memory content may contain the entity name for readability, but the `entity_refs` field is the authoritative link.

---

## Right-to-Forget

Entity tagging enables right-to-forget compliance. The process is surgical: query by entity reference, retire each relevant memory, log the action.

### Process

1. An erasure request is received and authorized through the enterprise's standard compliance workflow.
2. A compliance officer or authorized data steward queries all memories carrying the entity's reference via `entity_refs`.
3. For each identified memory: set `validation_status` to `retired`, set `retirement_reason: right_to_forget`.
4. Log the action in the immutable audit trail with: authorization reference, entity identifier, count of memories retired, timestamp.

```
Erasure request authorized
        |
        v
Query: all memories where entity_refs contains "customer:acme-corp"
        |
        v
For each memory:
  validation_status -> retired
  retirement_reason -> right_to_forget
  retirement_authorized_by -> [compliance officer reference]
  retirement_timestamp -> [now]
        |
        v
Audit trail entry:
  action: right_to_forget
  entity: customer:acme-corp
  memories_retired: 14
  authorized_by: [compliance officer reference]
  authorization_ref: [erasure request ID]
  timestamp: [now]
```

### What Right-to-Forget Does Not Do in MVP

- It does not selectively remove an entity from a memory that references multiple entities. If a memory references both `customer:acme-corp` and `customer:globex-inc`, and acme-corp requests erasure, the entire memory is retired. Selective entity removal from multi-entity memories is deferred.
- It does not distinguish between entity-specific and population-derived memories. All memories matching the entity ref are retired. Population promotion (where sufficiently aggregated memories lose individual entity linkage) is deferred.

This means MVP is conservative: it retires more broadly than necessary. That is the correct direction for compliance -- over-retiring is safe, under-retiring is not.

---

## What's Deferred

| Capability | Build When |
|-----------|-----------|
| **Entity origin classification** (entity_specific / cohort_derived / population_derived) | When the platform needs to distinguish between memories about one entity, a small group, and a large aggregate -- primarily for privacy compliance nuance |
| **Population promotion** (cohort -> population when contribution count crosses threshold) | When there are enough entity-derived memories that aggregated patterns should lose individual entity linkage |
| **Entity contribution count tracking** | When population promotion is implemented -- the count is what triggers promotion |
| **Selective entity removal from cohort memories** (retiring and recreating the memory without the specific entity) | When multi-entity memories are common enough that retiring the whole memory on a single entity's erasure request is too aggressive |

---

## When to Add Population Promotion

The trigger is when the platform accumulates enough entity-derived memories that two conditions emerge simultaneously:

1. **Privacy compliance nuance matters.** A memory derived from analyzing 50 customers' behavior is qualitatively different from a memory about one customer. Right-to-forget should not require retiring a population-level insight because one of 50 contributing customers requests erasure. Population promotion solves this by removing individual entity linkage once the contribution count crosses a threshold.

2. **Memory lifecycle management at scale.** Without population promotion, every entity-derived memory retains its entity references indefinitely. As the memory store grows, right-to-forget queries become expensive (scanning all memories for a single entity) and the blast radius of erasure requests grows (more memories to retire). Population promotion bounds this: once a memory is promoted to population-derived, it exits the entity-linked pool entirely.

The recommended promotion threshold from the full design is 20 entities. Below that, individual entity references are retained (cohort-derived). Above that, the memory is promoted to population-derived and entity references are dropped.

Until these conditions emerge, MVP's simple approach (tag everything, retire everything on erasure) is sufficient and safe.
