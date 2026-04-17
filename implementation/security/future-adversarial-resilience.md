# Future: Adversarial Resilience

The platform's trust model assumes good-faith actors. This capability addresses what happens when that assumption breaks -- when agents are manipulated, compromised, or systematically writing memories that bias other agents. Memory stores are high-value attack targets. A poisoned memory, once confirmed and propagated, shapes every agent decision that retrieves it. The audit trail captures what happened after the damage; adversarial resilience is what prevents the damage.

---

## Memory Threat Model

Four primary attack surfaces, ordered by blast radius.

### Attack Surface 1 -- Execution Agent Prompt Injection

An adversarial input to an execution agent causes it to write a false or biased record to working memory. If the consolidation agent promotes this without detecting the anomaly, it enters Activity as a confirmed memory.

- **Vector**: Crafted user input, malicious document, or poisoned external data source consumed during a task
- **Blast radius**: Task-scoped initially (working memory). Expands to Activity if consolidation agent does not catch it. Does not reach Process or Intent without further compromise.
- **Primary control**: The consolidation agent is the last line of defense before working memory observations become institutional knowledge.

### Attack Surface 2 -- Compromised Consolidation Agent

A consolidation agent is the domain specialist with write authority on its data product's Memory and Observability modules. If compromised, it can write arbitrary memories with full authority and correct provenance -- no authority chain violation, no anomaly visible at the memory level.

- **Vector**: Supply chain compromise of agent code, credential theft, model manipulation during deployment
- **Blast radius**: All Activity memories in the affected data product domain. Indirectly, Process gap detection and alignment agent behavior -- both downstream consumers of Activity Observability. Long-tail: if contaminated memories are reinforced, they influence escalation agent signals.
- **Primary control**: Behavioral monitoring -- the compromised agent's write patterns deviate from its established baseline even if individual writes appear legitimate.

### Attack Surface 3 -- Collaboration Flooding

Collaboration memories have the lowest governance bar -- any employee or agent can create them. They carry lower agent weight than confirmed Process or Activity memories, but they are not zero-weight, and they are consumed by the Collaboration detection agent for cross-team connection suggestions.

- **Vector**: Automated creation of Collaboration memories that misrepresent team activity, skills, or work-in-progress status; agent-suggested connections pointing to non-existent or misleading initiatives
- **Blast radius**: Low -- Collaboration memories do not participate in override chains. Risk is targeted misinformation (misdirecting collaboration suggestions, misrepresenting team capability) rather than systemic knowledge corruption.
- **Primary control**: Creation velocity monitoring; human review already required for agent-suggested connections.

### Attack Surface 4 -- Reinforcement Count Flooding

The memory strength model promotes memories based on reinforcement count and source diversity. An attacker who can generate many task contexts that appear to corroborate a false pattern can drive a false memory from `idea` to `pattern` to `confirmed` without any single write being obviously anomalous.

- **Vector**: Coordinated agent behavior generating corroborating observations; synthetic task contexts that read as high-diversity (different agents, different customers) but share a common manipulated lineage
- **Blast radius**: Scales with the breadth of the flood. A well-executed reinforcement campaign can promote false beliefs to `evidence_backed` confidence with high reinforcement count and slow decay -- the most durable form of memory corruption.
- **Primary control**: Source diversity verification -- genuine independence of sources must be confirmed, not assumed from surface-level agent identity differences.

### Blast Radius Summary

| Attack Surface | Entry Point | Blast Radius | Hardest to Detect |
|---|---|---|---|
| Prompt injection | Execution agent | Working memory --> Activity (if consolidation fails) | No -- consolidation is the checkpoint |
| Compromised consolidation agent | Activity write | Full data product domain | Yes -- correct authority, correct provenance |
| Collaboration flooding | Collaboration write | Collaboration layer only | No -- velocity monitoring is straightforward |
| Reinforcement flooding | Multiple execution agents | Any component that accepts reinforcement | Yes -- each individual observation appears legitimate |

---

## Pre-Write Validation Layer

Every agent-generated memory passes through a validation layer before being written to any component. The layer runs four checks in sequence.

### Check 1 -- Content Consistency

The proposed memory is compared against existing confirmed memories in the same domain using the two-stage clustering pipeline. The check asks:

- Does this memory directly contradict an existing confirmed memory at the same or higher component level?
- Does this memory claim to supersede an existing memory without carrying sufficient authority to do so?

If a contradiction is detected, the write is blocked and flagged for human review. The agent's write attempt is logged with the specific conflict identified.

### Check 2 -- Evidence Integrity

Every agent-generated memory must include evidence links. The validation layer verifies:

- Evidence links point to real, retrievable records (the referenced event, ticket, or interaction exists in the source system)
- The creating agent has read authority on the referenced source records
- Event timestamps are consistent with the agent's task window -- a memory cannot cite an event that postdates the task or falls outside the agent's active session

A memory with missing or unverifiable evidence links is written at `assumed` confidence only. It cannot be promoted to `anecdotal` or `evidence_backed` without resolving the evidence gap.

### Check 3 -- Source Diversity Verification

When a reinforcement event carries an `observation_count > 1` from the clustering pipeline, the layer verifies that the clustered observations are genuinely independent:

- Different initiating agents (verified against the agent registry, not just by agent ID)
- Different task lineages (different initiating user or orchestrator, verified via the authority chain)
- Different source data (different customer, event, or interaction record)

Clusters that fail independence verification are scored with a **diversity multiplier of 0.0** regardless of apparent count. A cluster of 50 observations traced to a single orchestrator lineage is treated as a single observation for diversity purposes. The cluster may still be written -- at `assumed` confidence -- but it does not benefit from count-based strength.

### Check 4 -- Authority Chain Coherence

For memories that claim to override an existing memory:

- The proposing agent must carry authority equal to or above the target memory's component level
- Override chains are checked for cycles (Memory A overrides B, which overrides A)
- The intersection rule is enforced: a sub-agent cannot claim override authority that its orchestrator does not hold

Any authority chain violation blocks the write entirely. Violations are logged against the agent's behavioral profile.

---

## Behavioral Monitoring

Behavioral monitoring watches for agents whose write patterns deviate from their established baseline. No single write needs to be anomalous -- the signal is in aggregate behavior over time.

### Monitoring Signals

| Signal | Anomaly Indicator |
|--------|-------------------|
| Write rate | Sudden spike: >3 sigma above the agent's rolling 30-day average in any 24-hour window |
| Confidence score distribution | Systematic shift toward `assumed` claims without corresponding evidence pattern change, or systematic shift toward `evidence_backed` without reinforcement count growth |
| Override frequency | Any override claim from an agent class not registered with override authority |
| Content semantic drift | >40% of writes in a 7-day window converge on a narrow semantic cluster relative to the agent's historical topic distribution |
| Cross-agent influence rate | A new memory appears in >20% of downstream agent query contexts within 48 hours of creation |
| Evidence link failure rate | Agent's evidence links fail integrity checks at a rate materially above its historical baseline |

### Cross-Agent Influence Tracing

The most dangerous pattern is not a single poisoned memory -- it is a bias chain: Agent A writes Memory X --> Memory X appears in Agent B's query context --> Agent B's outputs shift --> Agent B writes Memory Y that reinforces Memory X's direction.

Behavioral monitoring tracks influence chains by recording which memories appear in each agent's context at query time. When a new memory appears at unusual frequency across multiple agents' query contexts shortly after creation, it surfaces as an influence anomaly for human review.

This is a **read-path analysis**, not a write audit. The audit trail captures what was written; influence tracing captures what agents are actually reading and acting on.

---

## Memory Integrity Agent

Behavioral monitoring is the responsibility of a dedicated Memory Integrity Agent -- a cross-cutting observer outside the five agent classes defined in the agent taxonomy.

### Read Access

- All write events across all components (via the audit trail)
- Agent query logs (which memories were read by which agents and at what weight)
- The agent registry (to establish baseline behavioral profiles per agent)

### Write Authority

The Memory Integrity Agent does not write memories. It writes **integrity alerts** -- a separate record type -- surfaced to human reviewers when anomaly signals cross a configured threshold.

### Key Constraint

The Memory Integrity Agent never self-acts on anomalies. It cannot authorize quarantine. It surfaces the recommendation; humans authorize. This prevents a compromised Integrity Agent from using quarantine as a weapon to suppress legitimate memories.

---

## Quarantine and Rollback

When behavioral monitoring or human review identifies a contaminated memory or a compromised agent, quarantine isolates the contamination while preserving the full record for investigation.

### Quarantine States

A quarantined memory enters the `quarantined` validation status. It is not deleted and not immediately retired.

| Quarantine Status | Agent Visibility | Audit Trail |
|---|---|---|
| `quarantined` | Not surfaced -- zero weight in all agent query results | Preserved in full; flagged with quarantine trigger and authorizing human |
| `quarantine_investigation` | Not surfaced | Full read access for Memory Integrity Agent and authorized investigators |
| `quarantine_cleared` | Restored to pre-quarantine validation status | Quarantine event logged with clearing authority and rationale |
| `quarantine_retired` | Permanently retired; `retirement_reason: quarantine_retired` | Content preserved in audit trail; never deleted |

Quarantine is authorized by a human with Process-level authority for Activity memories, or Intent-level authority for Process memories. The Memory Integrity Agent surfaces the recommendation; humans authorize.

### Scope Identification -- Walking the Memory Graph

When a memory is quarantined, the Memory Integrity Agent walks the memory graph to identify all connected memories that may be affected:

```
Quarantined memory M
    |
    +-- Override chain:      M overrides M2, M3
    |                        --> M's override claim is suspect
    |                        --> M2, M3 may need consistency review
    |
    +-- Reinforcement:       M shares a cluster with M4, M5
    |                        --> M4, M5 were reinforced by the same tainted
    |                            observation chain --> flag for review
    |
    +-- Evidence links:      M cited Events E1, E2
    |                        --> if M's write was injected, E1, E2 may be fabricated
    |                        --> verify against source systems
    |
    +-- Influence chain:     M appeared in Agent A, B, C query contexts
                             --> surface influence alert: these agents' recent
                                 outputs may have been affected
```

The scope report is presented to the authorizing human before quarantine extends beyond the initial memory. Cascading quarantine -- extending to M2, M3, M4, M5 -- is a separate authorization decision.

### Rollback Procedures by Contamination Type

Rollback corrects what the contaminated writes changed. It uses the Memory Modification Agent as its execution arm.

| Contamination Type | Rollback Action |
|---|---|
| Memory created by compromised agent | Retire with `retirement_reason: quarantine_retired`. Prior state was nonexistent -- no content to restore. |
| Reinforcement count inflated by tainted observations | Reverse the tainted reinforcement events: decrement `reinforcement_count`, recalculate `confidence_score` and `decay_rate`. |
| Override applied by compromised agent | Remove the override link; restore the overridden memory to its prior validation status; recalculate effective precedence in the chain. |
| Collaboration memory created as part of influence campaign | Retire with `retirement_reason: quarantine_retired`; revoke all agent-suggested connections derived from it. |

Every rollback action is authorized by a human, executed by the Memory Modification Agent, and recorded in the audit trail. The contaminated memory is never silently deleted -- it is retired with provenance intact.

### Recovery Assessment

After rollback, the Memory Integrity Agent produces a recovery assessment for human review:

- Which agents queried the contaminated memories during the contamination window?
- Which agent outputs may have been influenced, and during what time period?
- Are there downstream memories -- written by other agents after consuming the contaminated memory -- that may carry secondary contamination?
- Does the blast radius warrant investigation of secondary memories, or is rollback of the primary contamination sufficient?

The recovery assessment is a human-readable report, not an automated action. Humans decide whether secondary contamination warrants further investigation.

---

## Depends On

- **Governance automation tiers** -- the pre-write validation layer and behavioral monitoring are the safety net that replaces universal human review under the automation model. Without the tiered model, adversarial resilience is handled by human reviewers catching anomalies manually.
- **Memory Integrity Agent** -- the dedicated cross-cutting observer that performs behavioral monitoring, influence tracing, and scope identification. Without this agent, there is no automated adversarial detection.
- **Numeric confidence model** -- source diversity verification, confidence scoring, and the diversity multiplier of 0.0 for failed independence checks all depend on the numeric confidence infrastructure.
