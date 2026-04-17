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
