# Working Memory — Performance Tier and Consolidation

> *What is an agent holding right now, and what is worth keeping?*

Working memory bridges the ephemeral state of an agent mid-task and the durable institutional knowledge captured in Activity. It operates below the four-component model as a performance tier — the infrastructure that makes agent-native operation possible at latency scales that the Activity layer alone cannot provide.

---

## Two Distinct Concepts

"Working memory" in this platform means two different things that must not be conflated:

| Concept | Description | Where it lives |
|---------|-------------|----------------|
| **Outcome capture** | What an agent did, observed, and learned — recorded after a task completes | Activity layer (Memory module within data products) |
| **In-flight state** | The ephemeral scratchpad an agent holds while a task is executing | Working Memory Tier (Tier 1) |

The Activity layer handles outcome capture well. The gap is in-flight state — particularly for tasks that span multiple data product domains simultaneously. An agent resolving a customer support issue may be touching Customer 360, Service, and Loyalty data products at once. No single data product's Memory module is the right home for the cross-domain context that agent holds mid-task.

---

## Three-Tier Architecture

```
TIER 1 — Hot / Ephemeral (Working Memory)
+----------------------------------------------------------+
|  In-memory store                                         |
|  Task-scoped, not domain-scoped                          |
|  Sub-millisecond latency                                 |
|  Volatile — lives only for task duration                 |
|                                                          |
|  Holds:                                                  |
|  - Intermediate results and decision checkpoints         |
|  - Cross-domain context spanning multiple data products  |
|  - Shared scratchpad for coordinating agents             |
|  - Interrupt/resume state for long-running tasks         |
|  - In-progress tool call results and reasoning steps     |
+------------------------------+---------------------------+
                               |
                               | consolidation on task completion
                               v
TIER 2 — Warm / Activity (Outcome Capture)
+----------------------------------------------------------+
|  Domain-scoped AI-Native Data Products                   |
|  The existing Activity layer                             |
|                                                          |
|  Holds:                                                  |
|  - Agent interaction logs (Memory module)                |
|  - Learned strategies (Memory module)                    |
|  - Operational events and outcomes (Observability)       |
|  - Current domain state (Domain module)                  |
+------------------------------+---------------------------+
                               |
                               | time-based rollup and pattern promotion
                               v
TIER 3 — Cold / Institutional (Long-Term Memory)
+----------------------------------------------------------+
|  Full historical Activity + Intent + Process             |
|  Enterprise-wide, governed, immutable audit trail        |
|                                                          |
|  Holds:                                                  |
|  - Historical Activity at full depth                     |
|  - Intent and Process memories                           |
|  - Collaboration records                                 |
|  - Cross-domain pattern analysis and gap detection       |
+----------------------------------------------------------+
```

Each tier has a distinct consistency model:

| Tier | Consistency | Durability | Scope | Latency |
|------|-------------|------------|-------|---------|
| Tier 1 (Hot) | Volatile | None — ephemeral | Task-local | Sub-millisecond |
| Tier 2 (Warm) | Eventual then durable | Persistent | Domain-local | Milliseconds to seconds |
| Tier 3 (Cold) | Strong | Immutable | Enterprise-wide | Seconds to minutes |

---

## Clustering

Before task completion events reach consolidation agents, the working memory tier applies semantic clustering within a time window. Similar observations across multiple task contexts are grouped into a single clustered signal carrying an observation count. This means consolidation agents never process raw duplicate events — high-volume execution fleets produce clustered, deduplicated signals. The observation count feeds directly into the memory strength model, so a cluster of many independent observations produces a strongly reinforced memory with a low decay rate.

---

## Tier 1 Design

### Task Scope

Every unit of working memory is bound to a **task context**, not a domain. A task context is created when an agent begins work and destroyed (or consolidated) when work completes. Snapshotting active Intent and Process memories at task start is critical — it ensures the agent operates against a consistent constraint set even if Intent or Process memories are updated mid-task.

### Shared Working Memory

When multiple agents collaborate on a single task, they share a Tier 1 working memory space scoped to the task context. This is the only place in the platform where agents have a shared, low-latency scratchpad without governance overhead.

```
shared_context:
  - agent:support-resolution-v2 wrote: "Customer tier is Platinum — check loyalty exceptions"
  - agent:loyalty-lookup-v1 wrote: "Loyalty exception found: waive reinstatement fee per policy"
  - agent:support-resolution-v2 read: loyalty exception, proceeding to resolution
```

Write coordination within Tier 1 uses optimistic concurrency — last write wins within a task context, with conflict logging for post-task review.

### Interrupt and Resume

Long-running tasks can be paused and resumed. On interrupt, the full Tier 1 state is serialized and held. On resume, the serialized state is reloaded into Tier 1 and the agent continues. Interrupted tasks that are never resumed eventually expire and follow the failure consolidation path.

---

## Consolidation Protocol

Consolidation is the mechanism by which Tier 1 ephemeral state becomes Tier 2 durable knowledge. It is performed by **Consolidation Agents** — domain-specialist agents that are triggered by task completion events and decide what is worth promoting into the relevant Activity data product.

When a task completes, the task context is published as a completion event. Each consolidation agent subscribed to relevant data products reads the context independently and makes its own promotion judgment. Consolidation is distributed, not centralized — the team that owns a data product owns the agent that decides what enters it.

```
Task completes → task context published
         |
    +----+----+----------+-----------+
    |         |          |           |
    v         v          v           v
Loyalty   Customer   Service     [other domain]
Consol.   360        Consol.     Consol.
Agent     Consol.    Agent       Agent
          Agent
    |         |          |           |
    v         v          v           v
dp:loyalty  dp:c360   dp:service  [data product]
Memory      Memory    Observability Memory
module      module    module        module
```

```
Task completes
     |
     +---> [Success path]
     |         Consolidation agents promote relevant observations to Activity
     |         Red-line proximity signals escalated immediately (do not wait)
     |         Task context archived with outcome summary
     |
     +---> [Failure path]
     |         Failure reason and last known state written as negative knowledge
     |         Partial results consolidated if any sub-steps completed successfully
     |         Task context archived with failure classification
     |
     +---> [Abandonment path]
               Reason for abandonment recorded if known
               Partial state discarded unless explicitly flagged for review
               Task context archived as dissolved
```

---

## Consolidation Examples

**Example 1: Customer Support Resolution (Acme Corp APAC)**

Task touches: dp:customer-360, dp:service, dp:loyalty

- **Customer 360 consolidation agent** — Acme Corp APAC requested local entity invoicing again. Third observation. Promotes to customer preference memory in dp:customer-360. Confidence upgraded from anecdotal to evidence-backed.
- **Service consolidation agent** — resolution required a manual APAC escalation workaround. Writes to dp:service Observability. Flags to the alignment agent.
- **Loyalty consolidation agent** — Platinum customer received standard resolution, no loyalty exception applied. Discards — expected behaviour, no signal worth promoting.

**Example 2: Close-the-Books (APAC Manual Reconciliation)**

Task touches: dp:finance

- **Finance consolidation agent** — manual reconciliation required again in APAC. Reinforces existing pattern in dp:finance Memory module. Does not create a duplicate record.
- Alignment agent (separate class) subsequently reads the reinforced Observability data and upgrades the Process gap severity — this happens outside the consolidation flow.

**Example 3: Churn Prediction Build (APAC + EMEA running independently)**

Two separate task contexts both complete. Both touched dp:loyalty and dp:customer-360.

- **Loyalty consolidation agent** — runs independently on each task context. Promotes feature engineering observations from both into dp:loyalty Memory module. No cross-task awareness at this stage.
- **Collaboration detection agent** (separate class) — reads both completed task contexts and detects semantic similarity in desired outcomes. Creates an agent-suggested connection between the APAC and EMEA teams.

---

## Relationship to the Four-Component Model

Working memory is infrastructure, not a fifth component. It does not participate in the Intent → Process → Activity cascade as a peer. Its relationship to the existing components is:

- **Intent**: Tier 1 snapshots active Intent memories at task start. Intent is read-only from working memory — agents cannot write back to Intent during task execution.
- **Process**: Tier 1 snapshots active Process memories and exceptions. Consolidation may surface new Process gap candidates, but these are flagged for human review — not written directly.
- **Activity**: Tier 2 is the Activity layer. Consolidation writes into Activity data product Memory and Observability modules.
- **Collaboration**: Active Collaboration memories relevant to the task are surfaced to Tier 1 at task start. If a task discovers overlap with another team's work, a new Collaboration memory can be suggested — following the normal agent-suggestion workflow, not written directly.

---

## Lifecycle

```
Created (task initiated)
    |
    +--> In Progress (agent executing, Tier 1 active)
    |         |
    |         +--> Paused (interrupt — state serialized)
    |         |         |
    |         |         +--> Resumed --> In Progress
    |         |         +--> Expired --> Abandoned
    |         |
    +--> Completing (consolidation running)
    |         |
    +--> Completed (consolidated to Tier 2, Tier 1 context destroyed)
    |
    +--> Failed (failure consolidation run, Tier 1 context destroyed)
    |
    +--> Abandoned (partial consolidation if applicable, Tier 1 context destroyed)
```

Tier 1 storage for a task context is always destroyed on exit from the lifecycle — either through successful completion, failure, or abandonment. Working memory does not persist. Only its consolidated output does.

---

## Governance

Working memory has the lowest governance bar of any layer — it is ephemeral infrastructure, not institutional knowledge.

| Aspect | Detail |
|--------|--------|
| **Creation** | Automatic — created on task initiation by the executing agent |
| **Write access** | Any agent participating in the task context |
| **Read access** | Agents in the task context; post-completion audit access for task owners |
| **Editing** | Unrestricted within task context — optimistic concurrency, last write wins |
| **Deletion** | Automatic on task lifecycle exit |
| **Audit** | Task context summary logged to Tier 2 Observability on completion |
| **Conflict resolution** | Last write wins within task; conflicts logged for post-task review |
