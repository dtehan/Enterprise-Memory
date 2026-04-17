# MVP Memory Strength Model

> Concept doc: [concepts/1-platform-overview.md](../../concepts/1-platform-overview.md)
> Full design: [archive/original/1. platform-overview.md](../../archive/original/1.%20platform-overview.md) Section 5a

---

## Overview

Memory strength answers the question: how much should we trust this memory? In the full design, strength is expressed through logarithmic confidence curves, four-tier source diversity multipliers, exponential decay rates, and a two-stage clustering pipeline. MVP simplifies to three attributes that capture the essential signal.

---

## MVP: Three Attributes

### 1. Reinforcement Count

The number of independent observations supporting this memory. First-class field on the memory record, not derived.

A memory observed once is an anecdote. A memory observed 30 times across different contexts is a pattern. Reinforcement count is the simplest measure of how grounded a memory is in repeated evidence.

```
reinforcement_count: 1    -- single observation
reinforcement_count: 12   -- multiple independent observations
reinforcement_count: 47   -- well-established pattern
```

Each time a consolidation agent encounters an observation that matches an existing memory, it increments the count and updates `last_reinforced_at`.

### 2. Source Diversity Flag

Binary classification of observation independence.

| Value | Definition |
|-------|-----------|
| `same_source` | All observations originate from the same agent or the same task context |
| `cross_source` | Observations originate from different agents or different task contexts |

A memory reinforced 20 times by the same agent working the same customer is weaker than one reinforced 5 times across different agents and different customers. The diversity flag captures this distinction at the coarsest useful granularity.

**How it's determined:** At each reinforcement event, the consolidation agent checks whether the new observation comes from a different agent or context than all prior observations. If yes, the flag transitions from `same_source` to `cross_source` and stays there.

### 3. TTL by Component

Configurable time-to-live per component. When a memory has not been reinforced within its TTL window, it is flagged as stale for human review. Stale memories are not automatically retired -- they are surfaced for a decision.

| Component | TTL | Rationale |
|-----------|-----|-----------|
| Intent | No TTL | Governed by deliberate review cycles, not observation frequency |
| Process (prescriptive) | No TTL | Versioned deliberately by process owners |
| Process (descriptive/gap) | 180 days | Gap records that persist without reinforcement may no longer reflect operational reality |
| Collaboration (active) | 90 days | Work-in-progress that has not been updated in 90 days is likely stalled or complete |
| Collaboration (agent suggestions) | 30 days | Agent suggestions that are not acted on expire automatically |
| Activity | 365 days | Operational patterns that are not reinforced within a year warrant review |

**Staleness is a flag, not a retirement.** A stale memory enters a review queue. A human decides whether to retire it, extend its TTL, or leave it active. The only exception is agent-suggested Collaboration memories, which auto-expire at 30 days without human intervention.

---

## Validation Status Transitions

MVP supports three forward transitions and one retirement path. No auto-promotion from `pattern` to `confirmed`.

```
IDEA  ────────────────>  PATTERN  ────────────────>  CONFIRMED
      reinforcement_count         human validation
      crosses 5, with at          required
      least one cross_source      (no auto-promotion
      observation                 in MVP)
```

### Transition: idea -> pattern

| Criterion | Threshold |
|-----------|-----------|
| `reinforcement_count` | >= 5 |
| `source_diversity` | `cross_source` (at least one observation from a different agent or context) |

When both criteria are met, the memory transitions to `pattern` status automatically. Pattern memories are surfaced to agents at medium weight and flagged as unvalidated.

### Transition: pattern -> confirmed

Human validation required. A human reviewer examines the pattern, its evidence, and its reinforcement history, and explicitly confirms it as institutional knowledge. No automated path exists in MVP.

### Transition: any status -> retired

Human review required. A human decides to retire a memory, sets `validation_status: retired` with a `retirement_reason`. Retired memories are not surfaced to agents but are preserved in the audit trail.

---

## How Agents Consume Memories by Status

| Validation Status | Agent Behavior |
|-------------------|----------------|
| `idea` | Low weight -- informational only, does not drive decisions |
| `pattern` | Medium weight -- surfaced as context, flagged as unvalidated |
| `confirmed` | Full weight -- treated as institutional knowledge |
| `retired` | Not surfaced -- historical record only |

---

## What's Deferred

| Capability | Build When |
|-----------|-----------|
| **Logarithmic confidence curves and numeric confidence scoring** | When the binary same/cross source distinction is insufficient for agent decision-making and a continuous score is needed |
| **Four-tier source diversity multiplier** (same agent/same customer, different agents/same customer, different agents/different customers, different classes/different domains) | When memory volume makes binary diversity insufficient to distinguish quality |
| **Exponential decay with per-band decay rates** | When TTL-based staleness is too coarse and confidence needs to erode gradually |
| **Two-stage clustering pipeline** (mem0 pre-clustering + Teradata matching) | When consolidation volume is high enough that duplicate memory creation is a real problem |
| **Confidence-gated auto-promotion** (pattern -> confirmed without human review) | When human review of pattern -> confirmed becomes a bottleneck and the Memory Integrity Agent is operational |
| **Population promotion triggers** (reinforcement count thresholds driving cascade promotion) | When memory volume warrants automated Process and Intent review signaling |

---

## When to Evolve

**Binary diversity -> multi-tier diversity:** When agents report that `cross_source` memories vary significantly in quality -- some confirmed across two agents on the same customer, others confirmed across five agent classes and three domains -- and the binary flag does not give them enough information to weight appropriately.

**TTL-based staleness -> exponential decay:** When the step-function nature of TTL (fully valid until the day it expires, then suddenly stale) causes problems. Exponential decay provides a gradual confidence erosion that better reflects how institutional knowledge ages.

**Human review of pattern -> confirmed becomes a bottleneck:** When the pattern review queue backs up consistently and high-confidence, high-diversity patterns are waiting weeks for human review that is essentially rubber-stamping. This is the trigger for confidence-gated auto-promotion and the governance automation model.

**Clustering needed at scale:** When consolidation agents are creating duplicate memories because they cannot efficiently check whether a semantically equivalent memory already exists. The two-stage clustering pipeline (mem0 pre-clustering + Teradata vector matching) solves this at volume.
