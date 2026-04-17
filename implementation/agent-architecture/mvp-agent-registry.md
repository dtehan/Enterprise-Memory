# MVP Agent Registry

Every agent operating in the platform must be registered. The registry is the foundation of the authority model -- it determines what each agent is permitted to write. No write succeeds without a registry lookup. See [concepts/7-agents.md](../../concepts/7-agents.md) for the full registry design.

---

## Registry Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `agent_id` | string | Yes | Unique identifier for this agent. Convention: `agent:{domain}-{class}-v{version}` (e.g., `agent:loyalty-consolidation-v2`). |
| `agent_class` | enum | Yes | Which MVP class: `execution` \| `consolidation` \| `alignment` |
| `domain` | string | Yes | Data product or process scope this agent operates within (e.g., `dp:loyalty`, `process:close-the-books`). Execution agents may have broader domain scope. |
| `version` | string | Yes | Current deployed version (e.g., `v2.1.3`). |
| `authority_level` | array of strings | Yes | Explicit list of what this agent is permitted to write. Each entry is a component:scope:module path. |
| `owned_by` | string | Yes | Team responsible for this agent (e.g., `team:loyalty-engineering`). |
| `status` | enum | Yes | Current lifecycle status: `active` \| `deprecated` \| `suspended` |
| `deployed_at` | timestamp | Yes | When this version was deployed. |

---

## Authority Level Examples

The `authority_level` field is an explicit allowlist. If a write target is not listed, the write is rejected.

**Execution agent:**
```json
{
  "agent_id": "agent:support-resolution-v1",
  "agent_class": "execution",
  "authority_level": ["working_memory:write"]
}
```

**Consolidation agent:**
```json
{
  "agent_id": "agent:loyalty-consolidation-v2",
  "agent_class": "consolidation",
  "authority_level": [
    "activity:dp:loyalty:memory:write",
    "activity:dp:loyalty:observability:write"
  ]
}
```

**Alignment agent:**
```json
{
  "agent_id": "agent:close-books-alignment-v1",
  "agent_class": "alignment",
  "authority_level": [
    "process:close-the-books:gap_records:write"
  ]
}
```

**Alignment agent with escalation mode:**
```json
{
  "agent_id": "agent:close-books-alignment-v1",
  "agent_class": "alignment",
  "authority_level": [
    "process:close-the-books:gap_records:write",
    "intent:review_requests:write"
  ]
}
```

---

## Authority Enforcement at Write Time

Every write operation is checked against the registry before it is accepted. This is enforced by the platform, not by the agent.

### Write Flow

```
Agent attempts write
    |
    v
Platform looks up agent_id in registry
    |
    +-- Not found? --> Write REJECTED. Unregistered agents cannot write.
    |
    v
Check agent status
    |
    +-- deprecated or suspended? --> Write REJECTED.
    |
    v
Check authority_level against write target
    |
    +-- Target not in authority_level? --> Write REJECTED.
    |
    v
Write ACCEPTED. Audit trail entry created.
```

### The Intersection Rule

When an agent operates as a sub-agent under an orchestrator, its effective write authority is the intersection of its own registered authority and its orchestrator's authority. Never additive.

```
Orchestrator authority:  [activity:dp:customer-360:memory:write,
                          activity:dp:service:memory:write]
Sub-agent authority:     [activity:dp:loyalty:memory:write,
                          activity:dp:customer-360:memory:write]

Effective authority:     [activity:dp:customer-360:memory:write]
```

An orchestrator cannot grant authority it does not hold. A sub-agent cannot exercise authority beyond what its orchestrator was permitted to initiate. This is enforced at write time by the platform.

### Enforcement Guarantees

- **No implicit authority.** An agent with no `authority_level` entries cannot write anything.
- **No authority escalation.** An agent cannot modify its own registry entry to expand authority.
- **Registry is the single source of truth.** Agent code, prompts, or configuration cannot override registry authority.
- **All rejections are logged.** Failed write attempts are recorded in the audit trail with the specific authority check that failed.

---

## Full Registry Record Example

```json
{
  "agent_id": "agent:loyalty-consolidation-v2",
  "agent_class": "consolidation",
  "domain": "dp:loyalty",
  "version": "v2.1.3",
  "authority_level": [
    "activity:dp:loyalty:memory:write",
    "activity:dp:loyalty:observability:write"
  ],
  "owned_by": "team:loyalty-engineering",
  "status": "active",
  "deployed_at": "2026-03-15T10:00:00Z"
}
```

---

## What Is NOT in MVP (and Why)

| Deferred Field | Reason for Deferral | Trigger to Add |
|----------------|---------------------|----------------|
| `successor_id` | Links deprecated agents to their replacement. Not needed until agent versioning produces enough turnover to require chain-of-succession tracking. | When the first agent deprecation occurs and provenance continuity matters. |
| `prompt_version` | Tracks the current prompt version identifier. Not needed until memory-to-prompt consolidation is implemented. | When behavioral guidance memories are promoted into agent prompts (memory-to-prompt consolidation). |
| `prompt_history` | Ordered list of prior prompt versions with change rationale and retired memory references. Same dependency as `prompt_version`. | When memory-to-prompt consolidation is implemented. |
| `deprecated_at` | Timestamp for when an agent version was retired. | When agent lifecycle management is formalized. |
| `declared_classification` | Security classification for external-context agents. | When multi-classification access control is built. |
| `behavioral_baseline` | Statistical baseline of the agent's write patterns used by the Memory Integrity Agent for anomaly detection. | When the Memory Integrity Agent is implemented. |
