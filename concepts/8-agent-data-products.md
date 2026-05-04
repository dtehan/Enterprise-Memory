# Agent Data Products

> *What has this agent done, learned, and become?*

Agent data products are a distinct class from domain data products. Where domain data products capture business reality fed in from source systems, agent data products capture agentic reality written by agent executions. The two classes share some implementation patterns -- temporal tracking, vector embeddings, audit trails -- but they are architecturally separate and serve fundamentally different purposes.

---

## The Core Distinction

```
Source systems   --feed-->  Domain data products    (outside-in)
Agent executions --write--> Agent data products     (inside-out)
```

**Domain data products** are shaped by the outside world. Their schema and content are governed by what happens in the business -- transactions, events, customer interactions. A loyalty data product exists because a loyalty program exists. Its content is determined by what customers do.

**Agent data products** are shaped by the inside world. Their content is governed by what agents do, learn, and become over time. A support resolution agent data product exists because a support resolution agent exists. Its content is determined by how that agent executes, adapts, and improves.

This directional difference has consequences throughout:

- **Ownership:** Domain data products are owned by domain teams. Agent data products are owned by the teams that build and deploy agents.
- **Decay vs. growth:** Domain data products decay when source systems stop feeding them. Agent data products grow richer as agents accumulate executions.
- **Query purpose:** Domain data products are queried to understand the business. Agent data products are queried to understand and trust the agents that serve the business.

---

## The Five-Module Architecture

Agent data products use their own module architecture, distinct from the six-module domain framework. Some modules have surface similarities to domain equivalents -- both use temporal tracking and vector embeddings -- but the purpose and content are different.

| Module | Purpose | Primary Writers | Primary Readers |
|--------|---------|----------------|----------------|
| **Identity** | Who the agent is and has been -- class, authority, scope, ownership, full version and capability history | Agent deployment pipeline, governance | All agents, governance, successor agents, audit |
| **Observability** | What the agent has done -- full task history | The agent itself (via working memory consolidation) | Performance analysis, audit, trust calibration |
| **Memory** | What the agent has learned -- cross-domain heuristics and effective patterns | Consolidation agents, human reviewers | The agent itself at task start, successor agents |
| **Eval Store** | How well the agent performs under controlled conditions | Agent-owning team, deployment pipeline | Deployment gates, trust calibration, successor agents |
| **Performance Profile** | How reliable the agent is in production | Alignment agents, observability pipeline | Orchestrators, cross-agent trust evaluation |

---

## Module Concepts

### Identity

Identity is temporal -- every state change produces a new versioned row rather than an in-place update. The current row captures what the agent is: its class, authority, scope, ownership, declared capabilities, domain scope, security classification (for agents that access external context), and current status. The row history captures how the agent got here: every version deployed, every capability change, every suspension event, and every migration of strategies and learnings between versions. Identity is both the starting point for any trust or governance question about an agent and the complete narrative of its evolution. Strategy migration references link predecessor knowledge to successor agents.

### Observability

The observability module is the agent's complete task history -- every task it has run, its outcome, duration, what data products it accessed, and who initiated it. Entries are written automatically on task completion. They are append-only. The observability module is the agent's track record: the raw material from which performance profiles are computed and trust is calibrated.

### Memory

The memory module is the agent's accumulated wisdom -- cross-domain heuristics and decision patterns that have proven effective across many executions. This is distinct from domain data product Memory modules, which capture domain-scoped observations. Memory module entries are agent-scoped: they describe how this agent should approach its work, not what a domain contains. Memory entries are the primary input the agent loads at task initialization alongside Intent and Process snapshots.

### Eval Store

The eval store captures the agent's performance under controlled conditions -- structured evaluation suites with known-good answers or expected behaviors, run results over time, and regression tracking across versions. Where the Performance Profile tells you how the agent performed in production, the Eval Store tells you how it performed when tested deliberately. This distinction matters: production metrics are noisy, influenced by input distribution and external system behavior. Evals are controlled, repeatable, and version-comparable.

### Performance Profile

The performance profile tracks the agent's reliability over time, computed continuously from the observability module and from feedback signals. It captures success rates, escalation rates, failure rates, memory promotion quality, and confidence calibration -- how well the agent's expressed confidence matches observed accuracy. Performance profile snapshots are retained permanently. The evolution of an agent's reliability over its lifetime is part of its institutional record.

---

## Agent Deprecation Protocol

When an agent is deprecated, its data product is not deleted -- it is archived. The successor agent's data product is linked to the predecessor's, and a formal migration event is recorded in both Identity histories.

The deprecation process ensures:

- **Strategy migration review:** Each strategy in the predecessor's Memory module is reviewed. Migrated strategies are written to the successor with provenance preserved. Retired strategies are marked with a retirement reason.
- **Provenance continuity:** Memories written by the deprecated agent retain their provenance link to the original agent ID. The archived data product provides full context on what that agent was and why it was replaced.
- **Permanent retention:** Deprecated agent data products are archived as read-only, permanently retained. Nothing is lost.

A memory written by a deprecated agent can always be traced back to the agent's archived data product to understand what that agent was, what it knew, and why it was replaced.

---

## Cross-Agent Trust Calibration

When an agent encounters a memory written by another agent, it can query that agent's data product to calibrate how much weight to give the memory. Trust calibration draws on three modules:

**From Identity** (current row and history):
- What class is the writing agent? (Consolidation agents carry different authority than execution agents)
- What domains is it authorized in? (A memory about loyalty from an agent with no loyalty domain scope is suspicious)
- Is it active or deprecated?
- Has this agent ever been suspended? (Suspension events in the Identity history are a trust signal)
- Was it deprecated for a capability failure or simply superseded?

**From Eval Store:**
- Is the writing agent currently passing its eval suites? (A failing agent's outputs warrant lower trust)
- What is its eval score trend -- improving, stable, or degrading?
- Are there regressions in the domain relevant to this memory?

**From Performance Profile:**
- What is the writing agent's memory contradiction rate? (High contradiction rate means lower trust)
- What is its confidence calibration score? (Poorly calibrated agents overstate certainty)
- What is its domain-specific performance in the relevant domain?

The trust calibration informs the consuming agent's weighting of the memory relative to other evidence -- it does not override the memory itself.

---

## Cross-Cutting Agent Data: The User-Context Graph

The agent data products described above are keyed by agent -- one product per agent, capturing what that specific agent is, has done, and has learned. There is a second kind of agent data product that cuts across agents and is keyed by **role** rather than by agent: the **user-context graph**.

The user-context graph captures, per role, where that role's work tends to land in memory -- which Activity data products its tasks consolidate from, which Process domains it raises gaps in, which Collaboration memories it touches. It is inside-out in the same sense as the per-agent products: agentic reality, written by aggregating across agent Observability, not fed in from a source system. But its purpose is different. Per-agent products tell us *who an agent is*; the user-context graph tells us *where a role typically operates* -- and that information shapes retrieval.

### Why a Graph

Without it, retrieval treats every user identically -- searching the entire memory space at uniform depth. That is unbiased but expensive and noisy: a finance role gets the same surface treatment of finance memory as a marketing role does, with no recognition that one is the role's home territory and the other is not.

With it, retrieval can go **deep and narrow** in a role's home territory and **wide and shallow** elsewhere. The graph is what makes that decision possible: it tells the retrieval agent which scopes count as "deep" for this role, and which count as "shallow."

### Role-Based, with Role-of-One as a Special Case

The graph is keyed by role, not by individual. Role gives a stable default that survives staff turnover and reduces sparsity for new hires. The individual-as-role-of-one case (a role with one member) is supported by the same mechanism -- the role abstraction subsumes both, with no separate per-individual code path. Right-to-forget operates at the role-membership layer rather than at the graph itself: removing an individual removes their contribution to the role's signal without disturbing the role's structure.

### Emergent, Not Assigned

The graph is built bottom-up from Observability data -- where do consolidations originate when a role initiated them, which gaps does it raise, which scopes does it touch repeatedly. It is never assigned by an administrator. This is consistent with the platform's broader pattern (gaps, tacit knowledge, cultural patterns are all emergent) and avoids the staleness of org-chart-derived role descriptions.

### Two Retrieval Profiles

A role's graph is read with two distinct profiles, named explicitly so that one does not silently override the other:

- **Task-relevance profile** (deep + narrow): for an Execution agent doing the role's work, the graph shapes retrieval toward the role's home territory.
- **Collaboration-detection profile** (shallow + wide): for the Collaboration Detection specialist, the graph is read inverted -- shallow in the home territory, wide across adjacent and distant territory -- so that cross-domain coordination opportunities continue to surface.

If only the task-relevance profile existed, the platform would entrench silos. Naming both as first-class profiles preserves Collaboration's signal.

### Three-Stage Retrieval Pipeline

The graph participates in retrieval as the second of three stages:

```
1. Hard authorization shapes the search space     (cannot see -> not retrieved)
2. The user-context graph re-ranks within space   (relevance + depth/breadth)
3. Soft policy filters at the end                 (downrank, not exclude)
```

Hard authorization comes first because retrieving forbidden content just to filter it is wasteful and a leak risk. The graph is a relevance and performance mechanism, not an access control mechanism. Soft policy ("this role does not usually need this, but is permitted to see it") applies post-rank so it does not prune by accident.

### Performance Argument

Beyond relevance, the graph is a performance mechanism: it pre-computes "where to look" so retrieval does not scan the whole memory space on every query. Latency-bounded retrieval at enterprise memory scale is hard without some form of locality hint, and an emergent role-keyed graph is a natural source of one.

### Governance

The graph contains identity-tagged behavioural data, so it inherits the constraints of the entity-memory module: right-to-forget operates at the role-membership layer. Like memory strength, the graph requires decay -- people switch roles, and stale graphs would over-narrow retrieval indefinitely. Graph maintenance is a curation responsibility: refresh on observed role-membership change, decay weights that are not reinforced by recent Observability.

---

## Relationship to the Agent Registry

The agent registry is a lightweight index -- a pointer to each agent's data product with the minimum fields needed for discovery and authority enforcement. The agent data product is where the substance lives.

```
Agent Registry (index)                Agent Data Product (substance)
+---------------------------+         +---------------------------+
| agent_id                  |-------->| Identity module (temporal)|
| agent_class               |         | Observability module      |
| authority_level           |         | Memory module             |
| owned_by                  |         | Eval Store module         |
| status                    |         | Performance Profile module|
| successor_id              |         |                           |
+---------------------------+         +---------------------------+
```

The registry is what the platform checks at write time for authority enforcement. The data product is what agents and humans query to understand capability, trust, and history.

---

## Governance Summary

| Aspect | Detail |
|--------|--------|
| **Creation** | Automatic on first deployment via agent deployment pipeline |
| **Identity updates** | Agent-owning team, through governed deployment process. Temporal -- each change produces a new versioned row |
| **Observability writes** | Automatic on task completion. Append-only |
| **Memory writes** | Consolidation agents (automated) and human reviewers (deliberate). Subject to reinforcement model |
| **Eval Store writes** | Suite definitions by owning team. Run results by deployment pipeline and owning team. Append-only for results |
| **Performance Profile writes** | Computed continuously by observability pipeline. No manual writes |
| **Deprecation** | Agent-owning team, with mandatory strategy migration review |
| **Retention** | Permanent, even after deprecation. Archived data products are read-only |
| **Access** | Identity (including history), Eval Store, and Performance Profile broadly visible. Observability and Memory visible to owning team, orchestrators, and governance |
