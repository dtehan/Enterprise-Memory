# Future: Governance Specialist Agents

The MVP relies on human review as the universal governance mechanism. As the platform scales, three specialist agents emerge to support automated governance: the Memory Integrity Agent (adversarial detection), the Memory Curation Agent (maintenance coordination), and the Memory Modification Agent (governed execution of authorized changes). None of these agents fit into the five numbered classes -- they are cross-cutting specialists with distinct authority profiles.

---

## Memory Integrity Agent

**Trigger condition**: Tier 1 and Tier 2 governance automation is enabled. The platform needs a safety net that replaces universal human review with behavioral monitoring and anomaly detection. The Memory Integrity Agent is the primary safety net for automated governance tiers -- if it fails silently, the automated governance tiers lose their safety net.

### Specification

| Attribute | Detail |
|---|---|
| **Trigger** | Continuous -- scheduled sweep plus real-time subscription to write events and query logs |
| **Read authority** | Audit trail (all write events across all components), agent query logs (read-path analysis), agent registry (behavioral baseline profiles) |
| **Write authority** | Integrity alerts only -- a separate record type, never a memory |
| **Does NOT write** | Any memory, gap record, Intent review, quarantine action -- all require separate human authorization |
| **Cadence** | Real-time on write events; scheduled sweep (daily) for influence chain analysis |
| **Scope** | Platform-wide -- no domain restriction |
| **Authority** | Read authority on all components (audit trail and query logs only). No write authority on memories. No self-authorization for quarantine. |

### Write-Path Signals (Real-Time)

| Signal | Anomaly Indicator |
|---|---|
| Write rate | Spike >3 sigma above rolling 30-day average in any 24-hour window |
| Confidence score distribution | Systematic shift toward `assumed` without corresponding evidence change, or toward `evidence_backed` without reinforcement count growth |
| Override frequency | Override claims from agents not registered with override authority |
| Pre-write validation failures | Agent repeatedly blocked by validation layer -- pattern of failures is as significant as individual failures |
| Authority chain violations | Sub-agent attempting writes beyond its orchestrator's registered scope |

### Anonymous Submission Signals (Real-Time)

| Signal | Anomaly Indicator |
|---|---|
| Submission rate | Spike above configured rate limit per channel per 24-hour window |
| Semantic clustering | High proportion of anonymous submissions within a short window converging on the same semantic area -- potential influence attempt even if each individual submission falls within rate limit |

### Read-Path Signals (Scheduled Sweep)

| Signal | Anomaly Indicator |
|---|---|
| Cross-agent influence rate | A memory appears in >20% of downstream query contexts within 48 hours of creation |
| Bias chains | Agent A writes Memory X, Agent B reads Memory X, Agent B's write distribution shifts toward Memory X's semantic cluster |
| Content semantic drift | An agent's write distribution converging on a narrow topic cluster relative to its historical baseline (>40% of writes in a 7-day window) |

### Alert Mechanism

When a signal crosses its configured threshold, the Integrity Agent writes an integrity alert containing:

- Signal type and specific measurement
- Agent(s) involved
- Memories flagged (with links to full audit trail entries)
- Recommended scope for investigation (connected memories that may warrant review)

The alert is surfaced to a human reviewer. The reviewer -- not the Integrity Agent -- decides whether to authorize quarantine. For Activity memories, Process-level authority is required. For Process memories, Intent-level authority.

### Why It Matters

Under the governance automation model, most agent-generated memory actions execute without human review. The Integrity Agent's behavioral monitoring and anomaly detection replace universal human review. This makes its reliability a platform-critical dependency:

- Monitoring signals must be tuned before Tier 1 automation is enabled for any action category
- False negative rates must be tracked as a platform health metric
- The Integrity Agent itself must be subject to independent health monitoring
- Periodic human audit of Tier 1 actions (sampling-based, not exhaustive) provides a check on the Integrity Agent's effectiveness

### Dependencies

- MVP memory record schema and audit trail
- Agent registry with behavioral baseline profiles
- Governance automation tiers (see future-automation-tiers.md) -- defines what the Integrity Agent is the safety net for
- Numeric confidence model (see future-extensions.md) -- for confidence anomaly detection

---

## Memory Curation Agent

**Trigger condition**: Intent changes need coordinated cascade review across Process and Activity. Memory-to-prompt consolidation becomes relevant. The platform needs an agent that identifies maintenance needs arising from normal operation -- stale memories, inconsistent downstream records, and behavioral guidance clusters ready for promotion.

### Specification

| Attribute | Detail |
|---|---|
| **Trigger** | Intent memory ratification / update / supersession (immediate); scheduled weekly sweep |
| **Read authority** | All memory components (validation status, confidence scores, decay state, `intent_alignment` fields, `contributing_entities`); agent registry (behavioral guidance memories and prompt versions); Collaboration memories (working group status) |
| **Write authority** | `intent_cascade_working_group` governance coordination records only -- the one write action this agent takes, authorized by the Intent change event itself |
| **Does NOT write** | Any memory retirement, modification, or quarantine action -- all require human authorization |
| **Cadence** | Immediate on Intent change events; scheduled weekly sweep |
| **Scope** | Platform-wide -- no domain restriction |

### Intent Cascade Sweep (Immediate Trigger)

When an Intent memory is ratified, updated, or superseded, the Curation Agent scans for:

- Process memories referencing the changed Intent via `intent_alignment` or semantic similarity
- Activity data products whose Memory module metadata references the changed Intent
- Agent behavioral guidance memories with matching `intent_alignment`
- Agent registry prompt versions derived from behavioral guidance tied to the prior Intent

Each identified memory is scored:

| Score | Meaning | Priority |
|---|---|---|
| `directly_contradicts` | Memory explicitly conflicts with new Intent | 1 -- surface immediately |
| `potentially_inconsistent` | Memory shaped by prior Intent but doesn't obviously conflict | 2 -- surface for review |
| `aligned` | Consistent with both old and new Intent | Confirming -- logged, excluded from review queue |
| `unrelated` | Not affected by Intent change | Excluded |

The Curation Agent creates an `intent_cascade_working_group` governance coordination record:

```
intent_cascade_working_group created:
  record_type:         governance_coordination
  trigger:             [reference to changed Intent memory]
  participants:        [Process owners of flagged processes,
                        data product leads for flagged Activity DPs,
                        human authority who ratified the Intent change]
  mandate:             Review flagged memories, decide which need updating,
                       coordinate updates through normal modification pathways
  sweep_results:       [prioritized list with inconsistency scores]
  status:              active
```

Working group closure requires: all `directly_contradicts` memories addressed, all `potentially_inconsistent` memories reviewed and classified, and sign-off from the human authority who ratified the Intent change.

### Weekly Sweep

The weekly sweep identifies:

- Memories with `effective_confidence` below the configured stale floor (by component)
- Process gap records open and unreviewed beyond the configured staleness window
- Collaboration memories with `status: paused` beyond the configured inactivity threshold
- Intent cascade working groups open beyond configured completion window -- escalated back to ratifying authority
- Agent behavioral guidance memory clusters meeting memory-to-prompt promotion criteria

### Memory-to-Prompt Consolidation Identification

When the weekly sweep finds a cluster of behavioral guidance memories for a specific agent meeting promotion criteria (all `confirmed`, `reinforcement_count` >= configured threshold, diversity multiplier >= 1.0, semantically convergent), the Curation Agent generates a consolidation candidate alert for the agent's owning team.

The Curation Agent does not draft prompt language -- that is a human responsibility. It surfaces the cluster with evidence: which memories, their reinforcement counts, their diversity scores, and a semantic summary of the convergent principle.

### Distinction from Integrity Agent

The Integrity Agent watches for adversarial or anomalous behavior. The Curation Agent watches for maintenance needs arising from normal platform operation. They are complementary, not overlapping:

- Integrity Agent: "Is something wrong? Is the system under attack? Are agents behaving abnormally?"
- Curation Agent: "Is something stale? Is something inconsistent after an Intent change? Is something ready for consolidation?"

### Dependencies

- MVP memory record schema and audit trail
- MVP Intent component with change events
- MVP Process component with gap records
- Numeric confidence model (see future-extensions.md) -- for decay-based staleness detection
- Agent registry with prompt version tracking

---

## Memory Modification Agent

**Trigger condition**: Dispute resolution or authorized corrections need a governed execution arm. The platform needs an agent that can execute memory modifications under strict authorization, with full audit trail, without any self-initiation capability.

### Specification

| Attribute | Detail |
|---|---|
| **Trigger** | Authorized modification recommendation from an authorized source |
| **Read authority** | Target memory, modification recommendation, authorization chain |
| **Write authority** | Modified memory -- content updated, full diff retained in audit trail, authorization chain recorded |
| **Does NOT self-initiate** | The modification agent has no detection or judgment capability. It executes authorized recommendations only. |
| **Does NOT write** | New memories, gap records, Intent reviews -- only modifications to existing memories |
| **Cadence** | On demand -- triggered per authorized recommendation |
| **Scope** | Any component, any memory -- governed by the authority level of the recommendation source |

### Key Principle

The separation of recommendation and execution is deliberate. The agent that identifies a problem or resolves a dispute is not the same agent that makes the change. Keeping these roles distinct preserves the integrity of the authorization chain and ensures every modification has a clear record of who decided it, why, and what changed.

### Authorization Sources

| Recommendation Source | Target Component |
|---|---|
| Problem resolution pathway (customer rectification) | Activity or Collaboration |
| Dispute resolution agent team outcome | Any component at or below the dispute escalation level |
| Process owner review | Process |
| Alignment agent escalation (authorized) | Process gap records |
| Internal audit finding | Any component, with appropriate authority sign-off |
| Intent-level review outcome | Intent |
| Right-to-forget compliance request | Entity-specific and cohort-derived memories (see future-extensions.md entity origin tracking) |
| Quarantine rollback authorization | Any component -- executing quarantine, rollback, and retirement actions |

### Audit Trail

Every modification writes a complete record:

- **Who authorized** the change (human authority + agent recommendation source)
- **Why** the change was made (recommendation rationale)
- **What changed** (full diff -- prior content preserved, never deleted)
- **When** the change was executed

The prior version of the memory is never lost. The audit trail is immutable.

### Rollback Actions

When quarantine or contamination rollback is authorized, the Modification Agent executes:

| Contamination Type | Rollback Action |
|---|---|
| Memory created by compromised agent | Retire with `retirement_reason: quarantine_retired` |
| Reinforcement count inflated by tainted observations | Reverse tainted reinforcement events: decrement count, recalculate confidence and decay |
| Override applied by compromised agent | Remove override link; restore overridden memory to prior validation status |
| Collaboration memory from influence campaign | Retire with `retirement_reason: quarantine_retired`; revoke derived agent-suggested connections |

### Dependencies

- MVP memory record schema and audit trail
- MVP governance model with authority levels
- Memory Integrity Agent (above) -- for quarantine recommendations
- Entity origin tracking (see future-extensions.md) -- for right-to-forget execution
