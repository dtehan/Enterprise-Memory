# MVP Agent Data Product

> Concept doc: [concepts/8-agent-data-products.md](../../concepts/8-agent-data-products.md)
> Full design: [archive/original/8. agent-data-products.md](../../archive/original/8.%20agent-data-products.md)

---

## The Core Distinction

```
Source systems   ──feed──>  Domain data products    (outside-in)
Agent executions ──write──> Agent data products     (inside-out)
```

Domain data products capture business reality fed in from source systems. Agent data products capture agentic reality written by agent executions. The two classes share implementation patterns (temporal tracking, vector embeddings, audit trails) but are architecturally separate and serve different purposes.

Domain data products are queried to understand the business. Agent data products are queried to understand and trust the agents that serve the business.

---

## MVP: Four Modules

The full design specifies five modules. MVP implements four. The remaining module (Performance Profile) is deferred until cross-agent trust calibration justifies the complexity.

| Module | Purpose | Primary Writers | Primary Readers |
|--------|---------|----------------|----------------|
| **Identity** | Who the agent is | Agent deployment pipeline | All agents, governance |
| **Observability** | What the agent has done | The agent itself (via working memory consolidation) | Performance analysis, audit |
| **Memory** | What the agent has learned -- cross-domain heuristics and effective patterns | Consolidation agents, human reviewers | The agent itself at task start, successor agents |
| **Eval Results** | How the agent performs under controlled conditions | Agent-owning team, deployment pipeline | Deployment gates, trust calibration |

---

### Identity

Identity is temporal -- every state change produces a new versioned row rather than an in-place update. The current row captures what the agent is: its class, authority, scope, and ownership. The row history captures how the agent got here: every version deployed, every capability change, every suspension event.

This mirrors the agent registry but is the full record. The registry is the lightweight index (a pointer with minimum fields for discovery and authority enforcement). The Identity module is where the substance lives.

```
Agent Registry (index)                Agent Data Product (substance)
+---------------------------+         +---------------------------+
| agent_id                  |-------->| Identity module           |
| agent_class               |         | Observability module      |
| authority_level           |         | Memory module             |
| owned_by                  |         | Eval Results module       |
| status                    |         +---------------------------+
| successor_id              |
+---------------------------+
```

| Field | Description | Example |
|-------|-------------|---------|
| `agent_id` | Unique identifier | `agent:support-resolution-v3` |
| `agent_class` | Class from the agent taxonomy | `execution` |
| `version` | Deployed version | `v3.1.2` |
| `domain_scope` | Domains this agent is authorised to operate in | `[dp:customer-360, dp:service, dp:loyalty]` |
| `authority_level` | What this agent is permitted to write, by component and module | `{activity: {service: [memory, observability]}}` |
| `owned_by` | Team responsible for this agent | `team:service-engineering` |
| `deployed_at` | When this version went live | `2026-03-01` |
| `status` | Current lifecycle status | `active` \| `deprecated` \| `suspended` |
| `capabilities` | Declared capabilities and tools available to this agent | `[crm-lookup, loyalty-query, escalation-write]` |

---

### Observability

The agent's complete task history. Every task it has run, its outcome, what it touched, and who initiated it. Append-only.

Entries are written automatically by the working memory consolidation process on task completion.

| Field | Description | Example |
|-------|-------------|---------|
| `execution_id` | Unique task execution identifier | `exec:support-resolution-v3-20260410-0042` |
| `task_context_id` | Link to the working memory task context | `task:support-resolution-20260410-acme-0042` |
| `initiated_by` | Human or agent that started this task | `user:j.smith` |
| `started_at` | Task start timestamp | `2026-04-10T09:14:22Z` |
| `completed_at` | Task end timestamp | `2026-04-10T09:17:45Z` |
| `outcome` | Task result | `completed` \| `failed` \| `escalated` \| `abandoned` |
| `data_products_accessed` | Domain data products queried during execution | `[dp:customer-360, dp:service, dp:loyalty]` |
| `memories_promoted` | Count of memories consolidated to Activity from this task | `3` |
| `failure_reason` | If outcome is failed or abandoned, why | -- |

---

### Memory

The agent's accumulated wisdom — cross-domain heuristics and decision patterns that have proven effective across multiple executions. This is distinct from domain data product Memory modules, which capture domain-scoped observations. Memory module entries are agent-scoped: they describe how this agent should approach its work, not what a particular domain contains.

Strategies are loaded at task initialization alongside Intent and Process snapshots, giving the agent its full operational context before it begins work.

**Who writes strategies:**

- **Consolidation agents**: write strategies automatically when a cross-domain pattern is detected during post-task consolidation. The consolidation agent identifies that the same decision heuristic or sequencing pattern has appeared across multiple executions spanning different domains.
- **Human reviewers**: formalize observed agent behavior into explicit strategy records. This captures wisdom that emerges from reviewing observability data but that the consolidation agent did not detect automatically.

| Field | Description | Example |
|-------|-------------|---------|
| `strategy_id` | Unique identifier | `strat:support-resolution-v3-0012` |
| `strategy_type` | Category of strategy | `decision_heuristic` \| `sequencing_pattern` \| `escalation_trigger` \| `collaboration_pattern` |
| `content` | The strategy itself | "Always check loyalty tier before proposing compensation. Platinum and Gold customers have pre-approved compensation thresholds that bypass standard approval." |
| `derived_from` | Execution IDs that produced this strategy | `[exec:..., exec:..., exec:...]` |
| `reinforcement_count` | How many executions have confirmed this strategy | `47` |
| `diversity_flag` | Whether confirmations span multiple independent sources or domains | `true` |
| `ttl_days` | Days before the strategy expires if not reinforced (per MVP strength model) | `180` |
| `domain_scope` | Which domains this strategy applies across | `[dp:loyalty, dp:service]` |
| `last_reinforced_at` | Most recent confirming execution | `2026-04-09T14:22:00Z` |
| `status` | Active or retired | `active` \| `retired` |
| `migrated_from` | If inherited from a predecessor agent | `agent:support-resolution-v2:strat:0008` |

MVP uses the same strength model as domain memories: reinforcement count + diversity flag + TTL. This avoids requiring the numeric confidence model while still providing meaningful signal about strategy reliability. Strategies with high reinforcement counts from diverse domains are trusted more than single-domain, low-count entries.

---

### Eval Results

Simplified eval tracking for MVP. Captures agent performance under controlled conditions at the run level. This is enough to gate deployments and track regressions without the full eval infrastructure (suite definitions, individual case records, deployment gating workflows).

| Field | Description | Example |
|-------|-------------|---------|
| `eval_run_id` | Unique identifier | `run:support-resolution-v3.1.2-20260410-001` |
| `agent_version` | Specific version evaluated | `v3.1.2` |
| `run_timestamp` | When the run was executed | `2026-04-10T08:00:00Z` |
| `triggered_by` | What initiated this run | `deployment_pipeline` \| `manual` \| `scheduled` |
| `overall_score` | Aggregate score across all cases | `0.94` |
| `overall_result` | Pass/fail result | `passed` \| `failed` \| `passed_with_warnings` |
| `critical_case_pass_rate` | Proportion of critical cases passed | `1.0` |
| `regressions` | Cases that passed in baseline but failed in this run | `[{case_id: ..., failure_detail: "..."}]` |
| `comparison_baseline` | The prior run this result is compared against | `run:support-resolution-v3.1.1-20260401-001` |

---

## Agent Deprecation Protocol

When an agent is deprecated, its data product is archived, not deleted. The successor is linked. The observability module is retained permanently. Strategies in the Memory module are reviewed and migrated to the successor.

```
Deprecation initiated
        |
        +---> Identity updated: status -> deprecated, successor_id set
        |
        +---> Successor agent's Identity linked (predecessor reference)
        |
        +---> Each strategy in predecessor Memory module reviewed:
        |         Migrated strategies written to successor Memory module
        |         migrated_from reference preserved
        |         Successor can reinforce or retire independently
        |         Retired strategies marked with retirement reason
        |
        +---> Memories written by deprecated agent:
        |         Provenance records retain deprecated agent_id
        |         Agent registry lookup resolves deprecated agent to its data product
        |         Archived data product provides full context on what that agent was
        |
        +---> Deprecated agent data product -> archived (read-only, permanently retained)
```

Nothing is lost. A memory written by a deprecated agent can always be traced back to the agent's archived data product to understand what that agent was, what it knew, and why it was replaced. Migrated strategies carry their full history — the `derived_from` execution IDs and reinforcement count all transfer.

---

## What's Deferred

| Module | Build When | Why Not Now |
|--------|-----------|-------------|
| **Memory: numeric confidence and decay** | Memory volume justifies the math | MVP Memory uses reinforcement count + diversity flag + TTL. Numeric confidence scores and per-strategy decay curves add precision but require the full confidence model. Build when strategy volume makes the simple model insufficient. |
| **Performance Profile** | Cross-agent trust calibration is needed | Build as a computed view over the observability module when agents need to assess each other's reliability. The observability module contains the raw data; the profile is a derived aggregation. |
| **Full Eval Store** (suite definitions, individual cases, deployment gating) | Eval infrastructure matures beyond simple pass/fail runs | MVP Eval Results capture the essential signal: did this version pass, what regressed, what's the baseline? Suite management and per-case tracking add value when eval suites are complex enough to need versioning and capability-scoped coverage tracking. |
| ~~**Lifecycle module**~~ | *Merged into Identity* | Identity is temporal -- each state change produces a new versioned row. The current row is the agent's current state; the row history is its full lifecycle. No separate module needed. |
