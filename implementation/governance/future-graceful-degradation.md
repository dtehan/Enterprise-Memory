# Future: Graceful Degradation

Even with the three-tier governance automation model handling two-thirds of governance actions automatically, the Tier 3 queue -- human approve-to-proceed -- can back up. This is most likely during periods of organizational change, when Intent reviews, ontology changes, and prompt consolidation requests cluster. The graceful degradation model defines what happens when Tier 3 exceeds capacity, so the system continues functioning rather than blocking.

---

## Trigger Condition

Graceful degradation activates when the Tier 3 governance queue exceeds its configured SLA. The typical triggers are:

- Organizational restructuring generating multiple Intent review requests simultaneously
- Strategic shifts producing cascading ontology changes
- Agent maturity milestones producing a wave of memory-to-prompt consolidation candidates
- Any period where the volume of high-consequence governance decisions outpaces the humans authorized to make them

---

## Queue Health States

The Tier 3 queue operates in one of three health states, each with defined system behavior.

| State | Definition | System Behavior |
|-------|-----------|-----------------|
| **Healthy** | Tier 3 items cleared within configured SLA (default: 5 business days) | Normal operations. No degradation mechanics active. |
| **Backlogged** | Tier 3 items exceed SLA; queue depth growing | Alert to governance owners. Tier 3 items assigned priority scores based on blast radius. Lower-priority items enter **provisional** status. |
| **Critical** | Tier 3 queue depth exceeds 2x SLA capacity, or any single item has waited >3x SLA | Escalation to executive authority. Provisional items capped at lower confidence ceiling. System begins deferring non-essential Tier 3 actions. |

State transitions are monitored continuously. The transition from Healthy to Backlogged is automatic based on queue metrics. The transition to Critical triggers an escalation alert to executive authority.

---

## Provisional Status

A provisionally accepted item is visible to agents but carries reduced weight. It sits between `pattern` and `confirmed` in the validation journey -- agent-accessible, but strength-capped.

| Attribute | Provisional Behavior |
|-----------|---------------------|
| Agent visibility | Visible -- surfaced in query results |
| Agent weight | Capped at `pattern` weight regardless of actual confidence score |
| Strength model | Reinforcement continues to accumulate; confidence score is calculated but the cap applies until human review clears |
| Decay | Standard decay applies; if confidence falls below 0.1 before review, the item is retired normally |
| Transition to confirmed | Human review clears provisional status; full confidence score takes effect |

Provisional status prevents the worst failure mode -- the system grinding to a halt because governance cannot keep up -- while making the backlog visible and ensuring unreviewed items do not carry full institutional authority.

### How Provisional Appears in the Validation Journey

```
IDEA  ──>  PATTERN  ──>  CONFIRMED
                  \
                   ──>  PROVISIONAL  ──>  CONFIRMED
                        (governance         (human review
                         backlog;            clears; full
                         capped weight)      weight restored)
```

A provisional memory that decays below 0.1 effective confidence before human review is retired normally -- the system self-corrects without requiring a governance decision.

---

## Queue Priority Scoring

When the queue enters Backlogged state, items are prioritized by blast radius. Lower numbers indicate higher priority.

| Priority | Action | Rationale |
|----------|--------|-----------|
| 1 | Quarantine authorizations | Security -- highest priority. A pending quarantine means a potentially compromised memory remains visible to agents. |
| 2 | Intent review requests | Strategic consequence. Intent shapes everything downstream. |
| 3 | Upper ontology changes | Cross-platform impact. Ontology changes affect all domain ontologies that inherit from the upper ontology. |
| 4 | Memory-to-prompt consolidation | Agent behavior change. Important but scoped to a single agent. |
| 5 | Cross-domain ontology alignment | Cross-team impact. Lowest Tier 3 priority because the two domains have been operating without the alignment declaration. |

### Priority Behavior Under Backlog

- **Priority 1-2 items remain approve-to-proceed regardless of queue state.** Quarantine authorizations and Intent review requests never enter provisional status. They block until a human with appropriate authority acts.
- **Priority 3 items enter provisional only under Critical state.** Upper ontology changes are held at approve-to-proceed during Backlogged state but may be provisionally accepted under Critical to prevent cascading blocks.
- **Priority 4-5 items are the first to enter provisional status.** Memory-to-prompt consolidation and cross-domain alignment enter provisional as soon as the queue transitions to Backlogged.

---

## Interaction with the Confidence Model

Provisional status interacts with the numeric confidence model (see [future-confidence-model.md](../memory-strength/future-confidence-model.md)) in a specific way:

- The confidence score continues to be calculated normally using the logarithmic base curve and source diversity multiplier
- Reinforcement events continue to accumulate and update the score
- The **cap** is on agent consumption weight, not on the underlying score -- so when human review clears the provisional status, the memory immediately takes effect at its true confidence level
- Decay operates on the actual confidence score, not the capped weight -- a high-confidence provisional memory with strong reinforcement will still be present when the human reviewer gets to it

---

## Depends On

- **Governance automation tiers** -- graceful degradation is the overflow mechanism for the Tier 3 queue. Without the three-tier model, all governance actions require human review and there is no queue to degrade gracefully.
- **Numeric confidence model** -- provisional status relies on confidence scoring and decay to self-retire items that lose relevance before human review arrives. Without numeric confidence, there is no mechanism for provisional items to age out naturally.
