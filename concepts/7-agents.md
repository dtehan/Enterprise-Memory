# Agents

> *Who are the agents, what do they do, and what are they allowed to touch?*

The platform is served by distinct classes of agents. Each class has a defined trigger, read/write authority, cadence, and scope. Conflating these classes creates governance ambiguity and architectural confusion -- a consolidation agent has no business touching Process gap records, and an alignment agent has no business reading individual task contexts.

---

## The Core Cascade

The three core agent classes form a cascade -- each class operates on the output of the one before it, moving from task-level execution up to process-level feedback.

```
CLASS 1 -- Execution Agents
Do work on behalf of humans or other agents
Write to: working memory only

        | task completes
        v

CLASS 2 -- Consolidation Agents
Promote working memory into Activity
Write to: Activity data product Memory + Observability modules

        | Activity accumulates, drift detected
        v

CLASS 3 -- Alignment Agents
Compare Activity against Process
Write to: Process gap records
```

---

## Class 1 -- Execution Agents

Execution agents do the work of the enterprise. They resolve support tickets, run analyses, prepare proposals, execute close-the-books steps. They are the agents most visible to humans.

| Attribute | Detail |
|-----------|--------|
| **Triggered by** | Human request, orchestrator agent, scheduled task, or event |
| **Reads** | Intent snapshot (at task start), Process snapshot (at task start), Activity data products (via Semantic and Search modules), Collaboration memories, working memory (shared task context) |
| **Writes** | Working memory only -- intermediate state, decision checkpoints, cross-domain context |
| **Cadence** | Continuous -- triggered on demand |
| **Scope** | Task-scoped. An execution agent operates within a single task context |

**Key Principle:** Execution agents are consumers of institutional knowledge, not producers. Their observations become institutional knowledge only after a consolidation agent reviews and promotes them. This separation ensures that the volume and noise of execution-level activity does not pollute the long-term knowledge store.

**Examples:** Customer support resolution agent, close-the-books automation agent, churn prediction build agent, sales proposal preparation agent, incident response agent.

---

## Class 2 -- Consolidation Agents

Consolidation agents sit at the boundary between working memory and Activity. They are triggered by task completion events, read the task context, and decide what is worth promoting into the relevant Activity data product.

| Attribute | Detail |
|-----------|--------|
| **Triggered by** | Task completion event published to working memory |
| **Reads** | Task context in working memory |
| **Writes** | Activity data product Memory modules, Activity data product Observability modules |
| **Cadence** | Near real-time -- triggered per task completion |
| **Scope** | Domain-specialist. One consolidation agent per Activity data product |

**Key Principle:** Consolidation agents are domain-specialist by design. The team that owns a data product also owns its consolidation agent -- it carries domain expertise about what observations are worth persisting. A generic consolidation service cannot make this judgment.

Not every task observation is worth promoting. Intermediate reasoning steps and tool call results are discarded. Final decisions and rationale are written to the Memory module. Unexpected states are flagged for alignment. Red-line proximity signals are escalated immediately.

If a pattern already exists in the data product, the consolidation agent reinforces it rather than creating a duplicate. Deduplication is a core consolidation responsibility.

**Examples:** Loyalty consolidation agent, customer-360 consolidation agent, service consolidation agent, finance consolidation agent.

---

## Class 3 -- Alignment Agents

Alignment agents operate entirely above working memory. They have no awareness of individual task contexts. Their job is to compare what Activity is showing against what Process says should happen -- and surface the gap.

| Attribute | Detail |
|-----------|--------|
| **Triggered by** | Scheduled cadence, Observability drift threshold, or data quality alert from Activity |
| **Reads** | Activity data product Observability and Domain modules |
| **Writes** | Process gap records -- creating new gaps or updating severity/trend on existing ones |
| **Cadence** | Scheduled (daily/weekly) or threshold-triggered |
| **Scope** | Process-domain-specialist. Understands the prescriptive definition for a specific process and compares it against Activity patterns |

**Key Principle:** Alignment agents are the primary feedback mechanism from operational reality back to Process design. They surface divergence -- not to enforce compliance, but to create visibility. A gap is not a failure; it is data.

Like consolidation agents, alignment agents check for existing gaps before creating new ones. If a gap already exists, they update severity, trend, and evidence. If divergence is within tolerance, they record it as a confirming observation.

**Examples:** Close-the-books alignment agent (Finance), support resolution alignment agent (Service), quote-to-close alignment agent (Revenue Operations), onboarding alignment agent (People Operations).

---

## Agent Lineage and Hierarchical Provenance

Execution agents frequently spawn sub-agents to handle specialist steps within a task. This raises the question of who owns the memories those sub-agents produce.

The platform uses a **hierarchical provenance chain** that preserves both specialist identity and accountability. Every memory written by a sub-agent carries: who actually wrote it, the orchestrator that initiated the task, and the human or system that initiated the orchestrator. This gives specialist identity preserved in provenance, an accountability chain intact up to the initiating human, authority ceiling enforced so sub-agents cannot exceed their orchestrator's authority, and auditability at both levels.

### The Intersection Rule

A sub-agent's effective authority is the **intersection** of its own registered authority and its orchestrator's authority -- not additive, not inherited, but the narrower of the two.

```
Orchestrator authority:  [dp:customer-360:memory, dp:service:memory]
Sub-agent authority:     [dp:loyalty:memory, dp:customer-360:memory]

Effective authority:     [dp:customer-360:memory]   <-- intersection only
```

An orchestrator cannot grant authority it does not itself hold. A sub-agent cannot exercise authority beyond what its orchestrator was permitted to initiate. This rule is enforced at write time by the platform -- it is not left to the agent to self-police.

### Depth and Trust Decay

Provenance chains should not grow unboundedly. A task that spawns an orchestrator that spawns a coordinator that spawns a sub-agent that spawns a worker creates a five-level chain -- and the effective authority at the bottom is the intersection of all five registered authority sets, which may be empty. In practice, orchestration depth should be limited to three levels (initiator, orchestrator, specialist sub-agent). Memories written beyond depth two should be flagged for human review. Deeper chains are a signal that task decomposition has become too complex.

---

## Specialist Roles

Beyond the three core classes, several specialist roles handle specific platform needs. These are acknowledged conceptually here; detailed specifications belong in implementation documentation.

### Escalation

Escalation detects when Process gaps have accumulated enough to warrant a review of strategic Intent. It reads across Process gap records regardless of domain and writes Intent review requests -- never Intent directly. Escalation agents surface signals; humans make decisions. Initially this operates as a mode of the Alignment class; at scale it becomes its own class.

### Pattern Surfacing

Pattern surfacing agents run across Activity looking for valuable knowledge that has never been articulated -- tacit knowledge (behavioral patterns that outperform prescribed process), cultural knowledge (entity-specific interaction norms), and negative knowledge (patterns of failure). Three variants watch for different signals. Their output is always a candidate, never a confirmed memory. A human must validate the knowledge before it enters the memory store.

### Collaboration Detection

A cross-cutting observer that reads across completed task contexts and active Collaboration memories to detect convergence -- teams working on similar problems who should be coordinating. It writes agent-suggested connections, not Collaboration memories directly. Suggestions require human acceptance.

### Memory Modification

The governed execution arm for authorized memory changes. It never self-initiates -- it only acts when a modification recommendation arrives from an authorized source with a complete authorization chain. The separation of recommendation and execution is deliberate: the agent that identifies a problem should not be the same agent that makes the change.

### Memory Curation

A cross-cutting maintenance agent responsible for identifying memories that need attention through decay, inconsistency with changed Intent, or consolidation readiness. It surfaces reports and candidate lists to human reviewers. The distinction from Memory Integrity is purpose: Curation watches for maintenance needs arising from normal platform operation.

### Memory Integrity

The adversarial and anomaly detection agent. It monitors write-path signals (agent write rate spikes, confidence score anomalies, authority chain violations), read-path signals (cross-agent influence rates, bias chains), and anonymous submission patterns. It writes integrity alerts only -- it has no authority to quarantine, rollback, or retire any memory autonomously. Under the governance automation model, the Integrity Agent is the primary safety net for automated governance tiers.

### Dispute Resolution Team

A structured multi-agent team convened when a cross-enterprise memory dispute is raised. Each member brings a distinct lens (Intent, Process, Activity, Partnership). The orchestrating agent synthesizes them into a resolution proposal for human decision. The team is convened on demand and dissolves when the dispute reaches resolution.

### Retrieval

A read-only specialist that materialises memory context for Execution and Collaboration Detection agents on demand. It executes a three-stage pipeline -- hard authorization shapes the search space, the user-context graph (see [agent-data-products](8-agent-data-products.md)) re-ranks within that space, and soft policy filters at the end. It supports two profiles: **task-relevance** (deep + narrow in the role's home territory) for Execution agents, and **collaboration-detection** (shallow + wide) for the Collaboration Detection specialist. Because the retrieval agent holds no write authority, it raises no governance concerns of its own; access decisions remain with the platform's authorization layer.

### User-Context Graph Builder

A maintenance specialist that observes Observability data across agents and emits the role-keyed user-context graph. It is conceptually adjacent to Pattern Surfacing -- both are emergent observers running over Observability -- but its output is not a memory candidate. It maintains a derived agent data product about *where roles work*, refreshed as Observability accumulates and decayed as role-membership changes. Right-to-forget is honoured at the role-membership layer: removing an individual removes their contribution to a row's weight without disturbing the row itself.

---

## Comparison Table

| Attribute | Class 1: Execution | Class 2: Consolidation | Class 3: Alignment | Specialist Roles |
|-----------|-------------------|----------------------|-------------------|-----------------|
| **Reads** | All components + working memory (snapshots at task start) | Working memory (task context) | Activity (Observability/Domain) | Varies by role |
| **Writes** | Working memory only | Activity (Memory/Observability) | Process gap records | Varies: review requests, candidates, alerts, connections, modifications |
| **Cadence** | On demand | Per task completion | Scheduled/threshold | Ranges from continuous (Integrity) to on-demand (Dispute Resolution) |
| **Scope** | Task | Domain | Process domain | Enterprise or platform-wide |
| **Volume** | High | High | Medium | Low |
