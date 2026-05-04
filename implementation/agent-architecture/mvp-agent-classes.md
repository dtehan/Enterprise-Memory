# MVP Agent Classes

The full agent taxonomy defines five agent classes plus several specialist agents (see [concepts/7-agents.md](../../concepts/7-agents.md) for the complete model). The MVP implements three core classes: Execution, Consolidation, and Alignment. These three cover the primary operational loop: do work, persist observations, detect divergence.

---

## Class 1 -- Execution Agents

Execution agents do the work of the enterprise. They resolve support tickets, run analyses, prepare proposals, and execute operational steps. They are the agents most visible to humans.

| Attribute | Detail |
|-----------|--------|
| **Trigger** | Human request, orchestrator agent, scheduled task, or event |
| **Read authority** | Intent (snapshot at task start), Process (snapshot at task start), Activity data products (via Semantic and Search modules), Collaboration memories, Working memory (shared task context) |
| **Write authority** | Working memory only -- intermediate state, decision checkpoints, cross-domain context |
| **Does NOT read** | Audit trail, agent query logs, agent registry internals |
| **Does NOT write** | Activity data products, Process gap records, Intent memories, Collaboration memories |
| **Cadence** | Continuous -- triggered on demand |
| **Scope** | Task-scoped. Operates within a single task context. |

### Key Principle

Execution agents are consumers of institutional knowledge, not producers. Their observations become institutional knowledge only after a consolidation agent reviews and promotes them. This separation ensures that execution-level volume and noise does not pollute the long-term knowledge store.

### Examples

- Customer support resolution agent
- Close-the-books automation agent
- Sales proposal preparation agent
- Incident response agent

---

## Class 2 -- Consolidation Agents

Consolidation agents sit at the boundary between working memory and Activity. They are triggered by task completion events, read the task context, and decide what is worth promoting into the relevant Activity data product.

| Attribute | Detail |
|-----------|--------|
| **Trigger** | Task completion event published to working memory |
| **Read authority** | Task context in working memory |
| **Write authority** | Activity data product Memory modules, Activity data product Observability modules -- for their assigned data product only |
| **Does NOT read** | Process gap records, Intent memories, other data products outside their domain, Collaboration memories |
| **Does NOT write** | Process gap records, Intent memories, Collaboration memories, other data products outside their domain |
| **Cadence** | Near real-time -- triggered per task completion |
| **Scope** | Domain-specialist. One consolidation agent per Activity data product. |

### Key Principle

Consolidation agents are domain specialists. The team that owns dp:loyalty also owns the loyalty consolidation agent. It carries domain expertise about what a loyalty-relevant observation looks like and whether it is worth persisting. A generic consolidation service cannot make this judgment.

### Consolidation Judgment

Not every task observation is worth promoting:

| Task Context Content | Consolidation Decision |
|----------------------|----------------------|
| Intermediate reasoning steps | Discard |
| Tool call results used in decision | Discard -- captured via Observability if needed |
| Final decision and rationale | Write to Memory module |
| Unexpected state or exception | Write to Observability, flag for alignment agent |
| Cross-domain pattern | Write as candidate insight to Memory module |

### Reinforcement vs. Creation

If a pattern already exists in the data product Memory module, the consolidation agent reinforces it (updates `last_reinforced_at`, increments `reinforcement_count`) rather than creating a duplicate. Deduplication is a core consolidation responsibility.

### Examples

- dp:loyalty consolidation agent
- dp:customer-360 consolidation agent
- dp:service consolidation agent

---

## Class 3 -- Alignment Agents

Alignment agents compare what Activity is showing against what Process says should happen, and surface the gap. They have no awareness of individual task contexts or working memory.

| Attribute | Detail |
|-----------|--------|
| **Trigger** | Scheduled cadence (daily/weekly), Observability drift threshold, or data quality alert from Activity |
| **Read authority** | Activity data product Observability and Domain modules, Process prescriptive definitions |
| **Write authority** | Process gap records -- creating new gaps or updating severity/trend on existing ones |
| **Does NOT read** | Working memory, Intent memories, Collaboration memories |
| **Does NOT write** | Activity data products, Intent memories or review requests, Collaboration memories |
| **Cadence** | Scheduled (daily/weekly) or threshold-triggered |
| **Scope** | Process-domain-specialist. Understands the prescriptive definition for a specific process and compares it against Activity patterns. |

### Key Principle

Alignment agents are the primary feedback mechanism from operational reality back to Process design. They surface divergence -- not to enforce compliance, but to create visibility. A gap is not a failure; it is data.

### Gap Creation vs. Reinforcement

Like consolidation agents, alignment agents check for existing gaps before creating new ones:

- If a gap already exists for this process: update severity, trend, and evidence links
- If no gap exists and divergence exceeds threshold: create a new gap record
- If divergence is within tolerance: record as a confirming observation (prescriptive and descriptive are aligned)

### Examples

- Close-the-books alignment agent (Finance)
- Support resolution alignment agent (Service)
- Quote-to-close alignment agent (Revenue Operations)

---

## Comparison Table

| Attribute | Execution | Consolidation | Alignment |
|-----------|-----------|---------------|-----------|
| **Does work** | Yes | No | No |
| **Reads working memory** | Yes | Yes | No |
| **Writes working memory** | Yes | No | No |
| **Reads Activity** | Yes (Semantic/Search) | Yes (task context) | Yes (Observability/Domain) |
| **Writes Activity** | No | Yes (Memory/Observability) | No |
| **Reads Process** | Yes (snapshot) | No | Yes (prescriptive) |
| **Writes Process** | No | No | Yes (gap records only) |
| **Reads Intent** | Yes (snapshot) | No | No |
| **Writes Intent** | No | No | No |
| **Reads Collaboration** | Yes | No | No |
| **Writes Collaboration** | No | No | No |
| **Cadence** | On demand | Per task completion | Scheduled/threshold |
| **Scope** | Task | Domain | Process domain |
| **Volume** | High | High | Medium |

---

## Escalation in MVP

The full architecture defines a Class 4 Escalation Agent that reads across Process gap records enterprise-wide and writes Intent review requests when gaps become systemic. In MVP, this function is handled as a mode of the alignment agent, not a separate class.

**How it works:** When an alignment agent detects a Process gap that crosses a configured severity threshold -- either a single critical gap sustained over time, or multiple gaps sharing a common root pattern -- the alignment agent writes an Intent review request in addition to the gap record.

**What this means in practice:**

- Alignment agents already read Process prescriptive definitions and Activity Observability. They have the context needed to assess gap severity.
- The Intent review request is a flag for human examination, not an Intent change. The authority chain for Intent changes remains with executive leadership.
- The alignment agent's write authority in MVP extends to: Process gap records + Intent review requests (when severity threshold is met).

**When to split into a separate class:** When the enterprise has enough alignment agents across enough domains that cross-domain pattern detection becomes valuable. The trigger is when gap patterns that span multiple processes and domains need to be detected -- a single alignment agent scoped to one process domain cannot see these. At that point, a dedicated escalation agent that reads across all gap records becomes necessary.

---

## Pattern Surfacing in MVP

The full architecture defines Class 5 Pattern Surfacing Agents (tacit, cultural, and negative knowledge agents) that run continuously across Activity looking for knowledge that has never been articulated. This is deferred from MVP.

**Why deferred:** Pattern surfacing agents require mature Activity data with sufficient volume and diversity to detect meaningful patterns. In MVP, the Activity layer is still being populated and the memory volume is too low for statistical pattern detection to produce reliable results.

**What MVP does instead:** Pattern detection happens through two existing mechanisms:

1. **Alignment agent gap analysis** -- When Activity consistently diverges from Process, the alignment agent surfaces this as a gap record. Many patterns that the full tacit knowledge agent would detect are first visible as persistent gaps.
2. **Human observation** -- Humans can create memories directly with `provenance: human_authored`. Process workarounds, cultural norms, and failure patterns can be captured manually until automated detection is viable.

**When to add:** When Activity data products have accumulated 6+ months of operational data and consolidation agents are producing a steady stream of observations. The signal-to-noise ratio in Activity needs to be high enough that pattern surfacing agents produce candidates worth reviewing rather than noise.

---

## Retrieval in MVP

The full architecture defines a Retrieval specialist that materialises memory context for Execution and Collaboration Detection agents through a three-stage pipeline shaped by a role-keyed user-context graph (see [future-retrieval.md](./future-retrieval.md) and [future-user-context-graph.md](../agent-data-products/future-user-context-graph.md)). This is deferred from MVP.

**Why deferred:** With low memory volume and a small agent population, uniform-depth retrieval over Activity Semantic and Search modules is sufficient. The user-context graph only earns its complexity when retrieval at uniform depth becomes too slow or too noisy.

**What MVP does instead:** Execution agents read Activity directly via Semantic and Search modules within their registered authorization. Hard authorization is enforced at the platform level. There is no graph-based re-ranking and no soft policy layer.

**When to add:** When retrieval latency or relevance becomes a measurable problem -- typically when memory volume per Activity data product crosses the threshold where uniform retrieval starts returning too many low-relevance results, or when Collaboration Detection signal degrades because relevance ranking does not distinguish home territory from adjacent territory. Retrieval and the user-context graph are co-dependent and should be built together.
