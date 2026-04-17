# Future: Pattern Surfacing Agent Class

The MVP implements three agent classes: Execution (Class 1), Consolidation (Class 2), and Alignment (Class 3). This document specifies Class 5 -- Pattern Surfacing Agents -- which detect emergent knowledge that has never been articulated: tacit knowledge, cultural norms, and failure modes.

---

## What It Is

Pattern surfacing agents run continuously across Activity looking for valuable knowledge that has never been articulated anywhere. Unlike alignment agents -- which compare Activity against a known Process baseline -- pattern surfacing agents have no baseline to measure against. They detect emergent signal: patterns that are real, consistent, and worth knowing, but that nobody has written down.

Their output is always a **candidate**, not a confirmed memory. A human must validate and articulate the knowledge before it enters the memory store. The agent makes the invisible visible; humans decide what it means.

---

## When to Build

Pattern surfacing becomes valuable when:

- **The platform has enough Activity data** that emergent patterns (tacit knowledge, cultural norms, failure modes) are detectable but not being captured by alignment agents
- **Alignment agents are producing gap records**, but the gaps represent only divergence from known Process -- they do not capture knowledge that was never formalized in the first place
- **Experienced employees leave** and institutional knowledge disappears because it was never written down -- the platform needs agents that can detect behavioral patterns before they are lost
- **Repeated failures occur** without institutional memory of prior attempts -- the organization keeps trying things that have already been shown not to work

---

## Three Variants

| Attribute | Tacit Knowledge Agent | Cultural Knowledge Agent | Negative Knowledge Agent |
|-----------|----------------------|-------------------------|-------------------------|
| **Looks for** | Enterprise-wide behavioral patterns that consistently outperform prescribed process | Entity-specific interaction patterns that deviate from enterprise norms successfully | Patterns of failure -- what was tried, didn't work, and why |
| **Runs across** | Activity (enterprise-wide) | Activity scoped to a specific entity (customer, org, region, team) | Activity + working memory failure logs |
| **Triggered by** | Scheduled sweep + reinforcement count thresholds | Entity-level Activity drift from enterprise baseline | Task failure events + Observability anomalies |
| **Writes** | Candidate tacit knowledge memories -- flagged for human review | Candidate cultural memories -- scoped to entity, flagged for human validation | Candidate negative knowledge memories -- flagged for human review |
| **Does NOT write** | Confirmed memories -- human validation required | Confirmed memories -- human validation required | Confirmed memories -- human validation required |
| **Cadence** | Scheduled (weekly) + threshold-triggered | Continuous -- triggered by entity-level Activity events | Near real-time on task failure, scheduled sweep |
| **Scope** | Enterprise-wide | Entity-scoped (customer, org, region) | Enterprise-wide |

---

## Tacit Knowledge Agent

Watches for behavioral sequences that consistently produce better outcomes than prescribed -- agents or people doing X before Y even though the process says Y before X, and the results are measurably better. When the reinforcement count and outcome differential cross a threshold, it surfaces a candidate.

**What it looks for**: Behavioral patterns where the actual execution consistently outperforms the prescribed process. The signal is a combination of sequence deviation and outcome improvement.

**Triggers**: Weekly sweep across Activity data products, plus threshold-triggered when reinforcement count on a detected pattern crosses a configured level.

**Example output**: "Support interactions where loyalty tier is checked before compensation is offered achieve 23% higher satisfaction scores across 847 observations. This sequence is not in the prescribed support process. Candidate tacit knowledge -- flagged for human review."

---

## Cultural Knowledge Agent

Watches for interaction patterns that are specific to a customer, organization, or region -- norms that experienced people carry but new people learn the hard way. Scoped entity data in Activity is the primary signal source.

**What it looks for**: Entity-specific behavioral patterns that deviate from enterprise norms but produce better results for that specific entity. The signal is entity-scoped drift combined with positive outcomes.

**Triggers**: Continuous -- triggered by entity-level Activity events that show drift from enterprise baseline. The agent compares entity-scoped interaction patterns against the enterprise-wide norm and flags statistically significant deviations with positive outcomes.

**Example output**: "Interactions with Acme Corp APAC consistently include an informal approval step from their regional procurement lead before formal sign-off. Deals where this step occurs in the first two interactions close 40% faster. No Process memory captures this. Candidate cultural memory scoped to customer:acme-corp, region:apac -- flagged for human validation."

---

## Negative Knowledge Agent

Watches for patterns of failure -- what was tried, didn't work, and how it ended. Failed task contexts, abandoned collaborations, retracted memories, and Observability anomalies are all signal sources. Without active capture, failure knowledge disappears.

**What it looks for**: Repeated failures sharing a common approach, discontinued initiatives without documented rationale, and outcome degradation following specific interventions.

**Triggers**: Near real-time on task failure events, plus scheduled sweep of Observability anomalies and abandoned/retracted patterns.

**Example output**: "Automated compensation offers to Platinum customers were attempted in 47 interactions between 2025-Q3 and 2025-Q4. Satisfaction scores were initially elevated then declined. The approach was discontinued. No record exists of why. Candidate negative knowledge memory -- flagged for human articulation."

---

## Validation Flow

All three variants produce candidates. How those candidates are governed depends on the governance automation tier.

### Confidence-Gated Auto-Promotion (Tier 1)

Single-domain pattern candidates that meet the confidence gate are auto-promoted from `pattern` to `confirmed` with audit trail only:

| Criterion | Threshold |
|---|---|
| `confidence_score` | >= 0.65 (evidence_backed tier) |
| `source_diversity_multiplier` | >= 1.0 (genuinely independent contexts) |
| `reinforcement_count` | >= 10 |
| Content consistency check | Passed -- no contradiction with existing confirmed memories |

Provenance for auto-promoted candidates: `automated` (agent-detected, confidence-gated). The Memory Integrity Agent monitors for anomalies in auto-promotion patterns.

### Monitored Candidates (Tier 2)

Cross-domain pattern candidates and candidates below the confidence gate are automated with monitoring. They execute but the Integrity Agent actively tracks their influence and flags statistical anomalies for human review.

### Human-Required Review (Tier 3)

Pattern clusters flagged for Intent alignment review require human approval -- approve-to-proceed.

### Full Validation Flow for Human-Reviewed Candidates

```
Agent detects pattern → Candidate memory created (status: candidate)
        |
        | Confidence gate check
        v
Meets gate? ──Yes──> Auto-promoted to confirmed (Tier 1)
        |             Provenance: automated (agent-detected, confidence-gated)
        No
        |
        | Surfaced to relevant human reviewer
        v
Human reviews candidate
        |
        +---> Validates and articulates → Candidate promoted to confirmed memory
        |                                  Provenance: hybrid (agent-detected, human-validated)
        |
        +---> Rejects → Candidate archived with rejection reason
        |                Agent learns: this pattern is not worth surfacing
        |
        +---> Defers → Candidate remains open, re-surfaced at next review cycle
```

---

## Key Principle

**Output is always a candidate; human validates.** Pattern surfacing agents detect signal that no one has articulated. The risk of false positives -- surfacing a "pattern" that is actually noise -- is inherent to the task. The candidate mechanism ensures that false positives are filtered by human judgment before entering the institutional knowledge store.

The only exception is confidence-gated auto-promotion under the governance automation model, which requires high confidence, high diversity, high reinforcement count, and content consistency -- all four gates must pass.

---

## Dependencies

- MVP Alignment agents (Class 3) -- producing the baseline gap records that Pattern Surfacing agents complement
- Activity data products with Observability modules (MVP) -- the primary data source
- Numeric confidence model (see future-extensions.md) -- for confidence-gated auto-promotion
- Memory Integrity Agent (see future-governance-agents.md) -- for monitoring auto-promotion patterns
- Governance automation tiers (see future-automation-tiers.md) -- for the tier classification of candidate governance
