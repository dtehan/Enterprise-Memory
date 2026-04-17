# Future: Governance Automation Tiers

The MVP governance model establishes human-in-the-loop review as the default for agent-generated memories. At scale, this creates a review volume that exceeds human capacity -- the most common failure mode of enterprise knowledge management systems. Governance overhead causes the system to atrophy, not because the principles are wrong, but because the operational burden of universal human review is unsustainable.

The governance automation model addresses this by inverting the default: **automation handles governance by default; human review is reserved for high-consequence decisions.** The safety net shifts from human reviewers to the Memory Integrity Agent's behavioral monitoring and the pre-write validation layer.

---

## The Three Tiers

Every agent-generated governance action -- memory creation, reinforcement, gap record, pattern candidate, curation recommendation -- falls into one of three tiers based on its blast radius.

### Tier 1 -- Fully Automated (Audit Trail Only)

These actions execute without human review. The full audit trail is preserved, and the Memory Integrity Agent monitors for anomalies.

| Action | Rationale |
|---|---|
| Class 2 consolidation of task observations into Activity | Domain-specialist agent with scoped authority; pre-write validation layer catches anomalies |
| Class 3 Alignment gap records | Descriptive -- they record a divergence, they don't change Process |
| Memory strength score updates (reinforcement, decay) | Mathematical; governed by the strength model |
| Routine memory curation and retirement of low-strength memories | Decay-driven; governed by retention policies |
| All Collaboration connections and agent-suggested connections | Lowest governance tier; auto-expire at 30 days if unacted upon |
| Ontology changes within a single domain's federated ontology | Owned by the data product team; follows their deployment lifecycle |

### Tier 2 -- Automated with Monitoring (Anomaly Triggers Human Review)

These actions execute automatically but are subject to active monitoring by the Memory Integrity Agent. When statistical anomalies are detected -- not when individual items arrive -- humans are alerted.

**Monitoring is not a queue. It is observability.** Humans are not reviewing every item -- they are reviewing dashboards, anomaly alerts, and statistical summaries. A queue creates backlog; monitoring creates situational awareness.

| Action | Monitoring Signal |
|---|---|
| Cross-domain pattern candidates from Class 5 agents | Unusual volume, semantic clustering anomalies, influence chain patterns |
| Memory retirement of high-strength items (confidence > 0.7, reinforcement > 20) | Unexpected retirement patterns; bulk retirement in a narrow window |
| Class 5 pattern candidates below the confidence threshold | Volume of low-confidence candidates rising above historical baseline |
| Memory Integrity Agent flags below quarantine threshold | Anomaly detected but below quarantine threshold -- monitored, not blocked |
| Population promotion events | Entity contribution count growth patterns; promotion velocity |

---

## Confidence-Gated Promotion Within Tier 2

Not all Tier 2 items carry equal risk. The memory strength model provides a natural confidence gate for items that would otherwise require active monitoring.

When a Tier 2 item meets **all four** of the following criteria, it is auto-promoted to Tier 1 treatment (audit trail only, no active monitoring alert):

| Criterion | Threshold |
|---|---|
| `confidence_score` | >= 0.65 (evidence_backed tier) |
| `source_diversity_multiplier` | >= 1.0 (genuinely independent contexts) |
| `reinforcement_count` | >= 10 |
| Content consistency check | Passed -- no contradiction with existing confirmed memories |

Items meeting all four criteria have strong evidence from diverse, independent sources and are consistent with existing institutional knowledge. The risk of auto-promotion is low; the cost of queuing them for review is high.

Items that do not meet all four criteria remain in Tier 2's monitoring regime. If no anomaly is detected and the item's confidence grows to meet the thresholds through subsequent reinforcement, it transitions to Tier 1 treatment automatically.

---

### Tier 3 -- Human Required (Approve-to-Proceed)

These actions block until a human with appropriate authority approves. This is the smallest tier -- limited to decisions with strategic or security consequences.

| Action | Required Authority |
|---|---|
| Intent review requests (Class 4 escalation output) | Executive / Intent-level authority |
| Quarantine authorization | Process-level authority (Activity memories), Intent-level authority (Process memories) |
| Shared upper ontology changes | Platform governance team |
| Memory Integrity Agent adversarial findings at quarantine threshold | Appropriate authority per target component |
| Cross-domain ontology alignment declarations | Joint: proposing team + target team + platform governance |
| Memory-to-prompt consolidation | Agent owning team + governance sign-off |

---

## Graceful Degradation

Even with two-thirds of governance actions fully automated, the Tier 3 queue can back up -- particularly during periods of organizational change, when Intent reviews and ontology changes cluster.

### Queue Health States

| State | Definition | System Behavior |
|---|---|---|
| **Healthy** | Tier 3 items cleared within configured SLA (default: 5 business days) | Normal operations |
| **Backlogged** | Tier 3 items exceed SLA; queue depth growing | Alert to governance owners; items assigned priority scores; lower-priority items enter **provisional** status |
| **Critical** | Queue depth exceeds 2x SLA capacity, or any single item has waited >3x SLA | Escalation to executive authority; provisional items capped at lower confidence ceiling; system begins deferring non-essential Tier 3 actions |

### Provisional Status

A provisionally accepted item is visible to agents but carries reduced weight. It sits between `pattern` and `confirmed` in the validation journey -- agent-accessible, but strength-capped.

| Attribute | Provisional Behavior |
|---|---|
| Agent visibility | Visible -- surfaced in query results |
| Agent weight | Capped at `pattern` weight regardless of actual confidence score |
| Strength model | Reinforcement continues to accumulate; confidence score is calculated but the cap applies until human review clears |
| Decay | Standard decay applies; if confidence falls below 0.1 before review, the item is retired normally |
| Transition to confirmed | Human review clears provisional status; full confidence score takes effect |

Provisional status prevents the worst failure mode -- the system grinding to a halt because governance can't keep up -- while making the backlog visible and ensuring unreviewed items don't carry full institutional authority.

### Queue Priority Scoring

When the queue enters backlogged state, items are prioritized by blast radius:

1. **Quarantine authorizations** -- security, highest priority
2. **Intent review requests** -- strategic consequence
3. **Upper ontology changes** -- cross-platform impact
4. **Memory-to-prompt consolidation** -- agent behavior change
5. **Cross-domain ontology alignment** -- cross-team impact, lowest priority in Tier 3

Items at priority 4 and 5 are the first to enter provisional status. Items at priority 1 and 2 remain approve-to-proceed regardless of queue state.

---

## Implications for the Memory Integrity Agent

This model makes the Memory Integrity Agent the primary safety net for Tier 1 and Tier 2 actions. Under the prior governance model, human reviewers provided a redundant check on every agent-generated action. Under the automation model, the Integrity Agent's behavioral monitoring, influence chain tracing, and pre-write validation layer catch what humans would have caught.

This means:

- The Integrity Agent's monitoring signals must be tuned before Tier 1 automation is enabled for any action category
- False negative rates on behavioral monitoring must be tracked as a platform health metric
- The Integrity Agent itself must be subject to independent health monitoring -- if it fails silently, the safety net is gone
- Periodic human audit of Tier 1 actions (sampling-based, not exhaustive) provides a check on the Integrity Agent's effectiveness

**The automation model does not eliminate human oversight. It restructures it:** from reviewing individual items to governing the system that reviews individual items.

---

## Dependencies

- Memory Integrity Agent (see future-governance-agents.md) -- the primary safety net for Tier 1 and Tier 2
- Numeric confidence model (see future-extensions.md) -- for confidence-gated promotion thresholds
- Memory-to-prompt consolidation capability (see future-governance-agents.md, Memory Curation Agent) -- for Tier 3 consolidation actions
- MVP governance model -- as the starting point that this model extends
- MVP pre-write validation layer -- for content consistency, evidence integrity, source diversity verification, and authority chain coherence
