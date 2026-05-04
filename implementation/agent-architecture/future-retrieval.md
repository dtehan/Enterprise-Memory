# Future: Retrieval Specialist

> Concept doc: [concepts/7-agents.md](../../concepts/7-agents.md) -- Specialist Roles section
> Companion: [implementation/agent-data-products/future-user-context-graph.md](../agent-data-products/future-user-context-graph.md)

---

## When to Build

Build the retrieval specialist when:

- Memory volume has grown to the point that uniform-depth retrieval is too slow or noisy for Execution agents to operate effectively
- The user-context graph is in place to shape retrieval -- or is being built alongside this agent (the two are co-dependent)
- Collaboration Detection's cross-domain signal is being lost in noise, and a separate retrieval profile is needed to preserve it

In MVP, Execution agents retrieve directly via Activity Semantic and Search modules. The retrieval specialist becomes necessary when that direct path no longer produces usable results at enterprise scale.

---

## What It Is

A read-only specialist that materialises memory context for other agents on demand. It executes the three-stage retrieval pipeline:

```
1. Apply hard authorization to constrain the search space
2. Re-rank within that space using the user-context graph for the requesting role
3. Apply soft policy filters at the end
```

It supports two profiles -- `task-relevance` and `collaboration-detection` -- both reading the same user-context graph but interpreting weights inversely. See [future-user-context-graph.md](../agent-data-products/future-user-context-graph.md) for the profile semantics.

Because the retrieval specialist holds no write authority, it raises no governance concerns of its own. Access decisions remain with the platform's authorization layer; the retrieval specialist operates within those boundaries rather than enforcing them.

---

## Authority

| Attribute | Detail |
|-----------|--------|
| **Trigger** | Synchronous request from an Execution or Collaboration Detection agent |
| **Read authority** | Activity Semantic / Search modules within the requester's authorized scope, the user-context graph, soft policy definitions |
| **Write authority** | None |
| **Cadence** | On demand, per request |
| **Scope** | Per request -- bounded by the requester's authorization |

The intersection rule (see concepts/7-agents.md) applies: the retrieval specialist's effective read authority on a given request is the intersection of its registered authority and the requester's authority. It cannot retrieve content the requester is not permitted to see, even if the retrieval specialist itself is registered with broader authority.

---

## Companion: User-Context Graph Builder

The retrieval specialist *reads* the graph; a separate maintenance specialist *writes* it.

| Attribute | Detail |
|-----------|--------|
| **Trigger** | Scheduled sweep, Observability volume threshold, or observed role-membership change |
| **Read authority** | Observability modules across agent data products; role-membership records |
| **Write authority** | The user-context graph (single writer per platform) |
| **Cadence** | Periodic sweep + threshold-triggered |
| **Scope** | Enterprise-wide |

The graph builder is conceptually adjacent to Pattern Surfacing (both are emergent observers running over Observability) but its output is a derived data product about *where roles work*, not a memory candidate. It is therefore a separate specialist, not a Pattern Surfacing variant.

The two agents must be built together -- the retrieval specialist has nothing to read without the builder, and the builder is wasted work without a reader.

---

## Profiles in Detail

### task-relevance

Used by Execution agents serving a role. Weights from the user-context graph are read as a depth budget: home scopes get deep semantic search, adjacent scopes get shallower search, distant scopes get a single-pass scan or are skipped entirely depending on the depth budget remaining.

The intent is to give the agent the most relevant context within latency budget, biased toward where the role has historically worked.

### collaboration-detection

Used by the Collaboration Detection specialist. Weights are inverted: home scopes get shallow coverage (the role already knows its territory), and adjacent and distant scopes get wider coverage. The intent is to surface convergence opportunities -- teams in different territories working on similar problems -- which would be missed by a task-relevance retrieval.

Both profiles read the same graph. Naming them as first-class profiles (rather than parameters of a single profile) makes the two-mode behaviour visible in the spec, so future edits do not silently collapse them into one.

---

## Open Questions

- **Soft policy layer.** Stage 3 of the pipeline assumes a soft policy mechanism exists -- "this role rarely needs this" downrank rules. MVP has no such layer. Whether to build it inside the retrieval specialist, as a separate platform service, or as a configuration on Activity data products is open.
- **Caching.** Retrieval results have natural temporal locality -- the same role asks similar questions repeatedly. A shared retrieval cache would be a performance win but requires invalidation logic that respects authorization changes.
- **Failure mode.** When the graph is stale or missing for a role (cold start, decay), the retrieval specialist should fall back gracefully to uniform retrieval rather than fail. Specifying that fallback explicitly avoids surprise downtime when the graph builder is offline.

---

## Dependencies

| Dependency | Status | Why Needed |
|-----------|--------|------------|
| User-context graph (future) | Co-dependent | Shapes retrieval beyond uniform depth |
| Role abstraction | Not in MVP | Retrieval is shaped per role |
| Hard authorization layer (MVP) | Available | Stage 1 of the pipeline |
| Soft policy layer | Not in MVP | Stage 3 of the pipeline -- needed but separable |
| Activity Semantic / Search modules (MVP) | Available | The retrieval substrate the specialist operates over |
