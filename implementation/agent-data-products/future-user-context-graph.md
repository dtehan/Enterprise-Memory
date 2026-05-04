# Future: User-Context Graph

> Concept doc: [concepts/8-agent-data-products.md](../../concepts/8-agent-data-products.md) -- Cross-Cutting Agent Data section
> Companion: [implementation/agent-architecture/future-retrieval.md](../agent-architecture/future-retrieval.md)

---

## When to Build

The user-context graph is deferred from MVP because it only becomes valuable when retrieval at uniform depth across the full memory space stops producing usable results.

The trigger is one or more of:

- Retrieval latency growing with memory volume to the point that Execution agents wait noticeably for context
- Execution agents repeatedly receiving low-relevance results outside their role's working area
- Collaboration Detection signal weakening because relevance ranking does not distinguish home territory from adjacent territory

In small deployments with low memory volume, naive retrieval is sufficient. Build the graph when role-keyed locality starts producing measurable retrieval lift.

---

## What It Is

A role-keyed agent data product that captures, per role, where that role's work tends to land in memory -- which Activity data products its tasks consolidate from, which Process domains it raises gaps in, which Collaboration memories it touches.

The graph is **inside-out** (agentic reality, written by aggregation across agent Observability), not outside-in (business reality from source systems). It is keyed by `role_id`, not by `agent_id`, which makes it a different kind of agent data product than the per-agent products in `mvp-agent-data-product.md`.

The graph is a **relevance and performance** mechanism. It is not an access control mechanism -- hard authorization remains a separate concern, applied before the graph participates in retrieval.

---

## Schema

A sparse weighted association from `role_id` to scope tuples. Role-of-one (a role with a single member) is represented identically to multi-member roles -- there is no separate per-individual schema.

| Field | Description | Example |
|-------|-------------|---------|
| `role_id` | Role identifier | `role:finance-controllership` |
| `member_count` | Current count of role members; 1 indicates role-of-one | `12` |
| `home_scopes` | Scopes where this role's work concentrates -- weighted | `[{scope: dp:finance, weight: 0.84}, {scope: dp:treasury, weight: 0.62}]` |
| `adjacent_scopes` | Scopes touched occasionally; lower weight | `[{scope: dp:audit, weight: 0.21}]` |
| `weight_source_count` | Reinforcement count behind weights | `2407` |
| `last_reinforced_at` | Most recent Observability event that updated this row | `2026-04-22T11:08:00Z` |
| `decay_status` | Whether the graph row is fresh, decaying, or stale | `fresh` \| `decaying` \| `stale` |

Weights are normalised within the row -- they express *where* this role works relative to itself, not absolute volume. A high-volume role and a low-volume role with similar working areas should produce similar shape, just different `weight_source_count`.

---

## Retrieval Profiles

The graph is read by retrieval agents (see [future-retrieval.md](../agent-architecture/future-retrieval.md)) with one of two profiles. Both must be supported -- omitting either changes platform behaviour materially.

| Profile | Used By | Reads Weights As | Effect |
|---------|---------|------------------|--------|
| `task-relevance` | Execution agents serving the role | Weights = depth budget | Deep search in home scopes, shallow elsewhere |
| `collaboration-detection` | Collaboration Detection specialist | Weights inverted = breadth budget | Shallow in home scopes, wide across adjacent and distant scopes |

The two profiles reading the same graph differently is what preserves Collaboration's cross-domain signal while still letting task-relevance retrieval go deep. If only `task-relevance` existed, the platform would entrench silos.

---

## Three-Stage Retrieval Pipeline

The graph participates only in stage 2:

```
Stage 1: Hard authorization shapes the search space
         (forbidden content is excluded before the graph sees the query)

Stage 2: User-context graph re-ranks within the authorized space
         (depth / breadth shaped by role and profile)

Stage 3: Soft policy applies at the end
         (downrank, not exclude -- "this role rarely needs this")
```

Hard authorization runs first because retrieving forbidden content to filter it is wasteful and a leak risk. The graph operates only over what the role is permitted to see.

---

## Governance

| Aspect | Detail |
|--------|--------|
| **Writer** | The user-context graph builder specialist (see [future-retrieval.md](../agent-architecture/future-retrieval.md)) -- single writer per platform |
| **Reader** | Retrieval specialist agents, in either profile |
| **Right-to-forget** | Operates at role-membership, not the graph itself. Removing an individual removes their Observability contribution to the row's weight without disturbing the row's structure. |
| **Decay** | Required. Rows not reinforced by recent Observability transition fresh -> decaying -> stale. Stale rows fall back to default uniform retrieval until reinforced. |
| **Refresh trigger** | Observed role-membership change, configurable cadence sweep, or Observability volume threshold. |
| **Retention** | The graph is a derived view -- it can be rebuilt from Observability if lost. Snapshots are retained for audit but are not authoritative. |

---

## Open Questions

- **Role abstraction.** MVP does not define roles as a first-class scoping dimension. The graph is the first thing in the platform that needs them, so adoption is gated on a role concept being added. Whether roles live in scoping (alongside org, domain, temporal, data product) or are introduced as a separate dimension is an open design choice.
- **Adjacency.** "Adjacent scope" is meaningful only if the platform can define adjacency between scopes. This may be derived from co-occurrence in Observability, or declared up-front as a scope graph.
- **Cold start.** A new role has no Observability and therefore an empty graph row. Falling back to a parent role (e.g. organisational hierarchy) is one option; falling back to uniform retrieval is another. Both work; the choice affects how quickly new hires get useful retrieval.

---

## Dependencies

| Dependency | Status | Why Needed |
|-----------|--------|------------|
| Observability (MVP) | Available | Primary signal source for graph weights |
| MVP scoping (4 dimensions) | Available | Scope keys for graph rows |
| Role abstraction | Not in MVP | The graph is keyed by role; a role concept is a prerequisite |
| Retrieval specialist (future) | Co-dependent | The graph is meaningless without an agent that reads it |
| Memory Curation Agent (future) | Helpful | Decay sweeps fit naturally as a curation responsibility |
