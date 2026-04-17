# MVP Governance Model

The full governance architecture defines a three-tier automation model, confidence-gated promotion, graceful degradation with queue health states, and provisional validation status (see [concepts/1-platform-overview.md](../../concepts/1-platform-overview.md) for the complete model). MVP simplifies this to a single principle: **human reviews everything above Activity.**

---

## Governance Matrix

| Action | Governance | Authority Required |
|--------|-----------|-------------------|
| Consolidation agent writes to Activity (Memory/Observability) | Automated with audit trail | Agent registry authority check |
| Alignment agent creates Process gap records | Automated with audit trail | Agent registry authority check |
| Memory reinforcement (count and timestamp updates) | Automated | Agent registry authority check |
| Process prescriptive changes | Human review required | Process owner |
| Intent review requests | Human review required | Executive authority |
| Intent creation or modification | Human required | Executive / board |
| Collaboration memory creation | No approval required | Any employee or agent |
| Memory retirement | Human review required | Component-appropriate authority |

### What "Automated with Audit Trail" Means

The agent performs the write. No human approves it in advance. But every write generates an immutable audit trail entry recording who, when, why, and what. If something goes wrong, the full record exists for investigation and rollback.

### What "Human Review Required" Means

The action blocks until a human with appropriate authority approves. The platform surfaces the review request; the human decides. No timeout auto-approves.

---

## Audit Trail Requirements

Every memory change -- create, edit, reinforce, override, retire -- is logged with four fields:

| Field | Description |
|-------|-------------|
| **Who** | The agent or human that made the change, including the full authority chain (orchestrator and initiator if applicable). |
| **When** | Timestamp of the change. |
| **Why** | Required justification. For automated writes, this is the agent's consolidation or alignment rationale. For human actions, this is a text justification. |
| **What** | Diff from the prior version. For creation, the full initial record. For reinforcement, the updated count and timestamp. For retirement, the reason. |

### Audit Trail Principles

- **Immutable.** The audit trail cannot be edited or deleted by any agent or human.
- **Complete.** Every change to every memory is recorded. No silent changes exist.
- **Queryable.** The audit trail supports queries by memory_id, agent_id, human, time range, and change type. This is the foundation for future behavioral monitoring.

---

## Conflict Resolution Precedence

When memories contradict each other, resolution follows a clear precedence order:

1. **Component hierarchy.** Intent overrides Process, which overrides Activity. Higher components carry more governance weight.
2. **Authority level.** Within a component, memories from higher-authority sources take precedence.
3. **Recency.** When authority is equal, more recently reinforced memories take precedence.
4. **Specificity.** A memory scoped to a specific customer overrides a general memory when dealing with that customer.

Collaboration memories do not participate in the override hierarchy. They inform and connect but do not carry governance authority over Intent, Process, or Activity.

Unresolved conflicts are flagged for human review.

---

## Review Cadence by Component

| Component | Standard Review Cycle | Triggered Review |
|-----------|-----------------------|------------------|
| **Intent** | Annually | On strategic shifts, leadership changes, M&A events |
| **Process** | Quarterly | On process changes, significant gap detection, regulatory changes |
| **Collaboration** | Monthly (active items) | When stalled, when items go unupdated for 60+ days |
| **Activity** | Continuous (via Observability) | On data quality alerts, schema changes, agent outcome degradation |

Review cadence is a governance rhythm, not an automation trigger. In MVP, reviews are calendar-driven and human-initiated.

---

## The No-Deletion Principle

No agent and no human deletes a memory. Deletion is not a mechanism available in the platform.

What the platform calls "removal" is always **retirement**:

- The memory's `validation_status` is updated to `retired`.
- A `retirement_reason` is recorded (e.g., `superseded`, `incorrect`, `no_longer_applicable`).
- The memory content is no longer surfaced to agents or in search results.
- The full record -- content, metadata, and all audit trail entries -- remains in the store.

### How Retirement Works

```
Memory identified for retirement
    |
    v
Human with component-appropriate authority approves
    |
    v
validation_status set to "retired"
retirement_reason recorded
audit trail entry created (who, when, why)
    |
    v
Memory no longer surfaced to agents or users
Full record preserved for audit and investigation
```

### Why No Deletion

- The audit trail's integrity depends on the guarantee that nothing is silently removed.
- An agent that could delete memories could also cover its tracks.
- Historical records have value -- understanding what was once believed and why it was retired is itself institutional knowledge.
- Compliance-mandated erasure (right-to-forget) is handled through retirement with entity reference clearing, not through deletion. This is a future capability built on the entity origin tracking deferred from MVP.

---

## What Is NOT in MVP (and Why)

| Deferred Capability | Description | Trigger to Add |
|---------------------|-------------|----------------|
| **Three-tier automation model** | Tier 1 (fully automated), Tier 2 (automated with monitoring), Tier 3 (human required). MVP uses a simpler binary: automated-with-audit-trail or human-required. | See "When to Add Automation" below. |
| **Confidence-gated promotion** | Automatic promotion from `pattern` to `confirmed` when confidence, diversity, and reinforcement thresholds are all met. In MVP, pattern-to-confirmed always requires human validation. | When memory volume makes universal human review of pattern-to-confirmed transitions unsustainable. |
| **Graceful degradation with queue health states** | Healthy/Backlogged/Critical states for the human review queue, with provisional status for items awaiting review. | When the three-tier model is implemented and Tier 3 queue management becomes necessary. |
| **Provisional validation status** | A status between `pattern` and `confirmed` for items awaiting human review under governance backlog. | When graceful degradation is implemented. |
| **Memory Integrity Agent** | Continuous behavioral monitoring, influence chain tracing, anomaly detection. The primary safety net for automated governance. | When Tier 1 automation is enabled. The Integrity Agent must be operational before any governance action moves to fully automated. |
| **Memory Curation Agent** | Automated identification of stale memories, Intent cascade sweep, memory-to-prompt consolidation candidates. | When Intent changes need automated downstream impact analysis, or when memory volume requires automated staleness detection. |

---

## When to Add Automation

MVP governance is intentionally conservative: humans review everything above Activity. This is correct when memory volume is low and the platform is new. It becomes a bottleneck when volume grows.

**The trigger to begin automating governance:** When human review volume consistently exceeds capacity and becomes a bottleneck -- specifically, when the time from "review requested" to "review completed" regularly exceeds the configured SLA (recommended default: 5 business days).

**The sequence for adding automation:**

1. **First:** Implement the Memory Integrity Agent with behavioral monitoring and anomaly detection. This is the safety net that replaces universal human review. It must be operational and tuned before any governance action is automated.
2. **Second:** Move low-risk, high-volume actions to Tier 1 (fully automated with audit trail): memory reinforcement updates, routine Activity consolidation, Collaboration connections. These are the highest-volume actions with the lowest blast radius.
3. **Third:** Move medium-risk actions to Tier 2 (automated with monitoring): cross-domain pattern candidates, high-strength memory retirement. The Memory Integrity Agent actively monitors these.
4. **Last:** Tier 3 remains human-required for high-consequence decisions: Intent review requests, quarantine authorization, upper ontology changes, memory-to-prompt consolidation.

Each step requires validation that the safety net is working before the next step is taken. The automation model is earned through demonstrated platform reliability, not assumed from the start.
