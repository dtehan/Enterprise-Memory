# MVP Security Model

> Concept doc: [concepts/1-platform-overview.md](../../concepts/1-platform-overview.md)
> Full design: [archive/original/1. platform-overview.md](../../archive/original/1.%20platform-overview.md) Section 6a

---

## Overview

The full security design includes four pre-write validation checks, behavioral monitoring with six anomaly signals, cross-agent influence tracing, a Memory Integrity Agent, quarantine states with rollback procedures, security classification inheritance, and an inter-enterprise protocol. MVP implements two layers. That is enough to prevent unauthorized writes and catch obvious contradictions.

---

## Layer 1 -- Authority Enforcement (at write time)

Every agent write is checked against the agent registry before it is accepted. Four checks, in order:

**Check 1: Is the agent registered and active?**

The agent_id must exist in the agent registry with `status: active`. Writes from unregistered agents, deprecated agents, or suspended agents are blocked.

**Check 2: Does the agent's authority_level include the target component and module?**

The agent registry records what each agent is permitted to write, by component and module. A consolidation agent with authority `{activity: {loyalty: [memory, observability]}}` can write to the loyalty data product's Memory and Observability modules. It cannot write to the service data product, and it cannot write to Process.

**Check 3: If the agent is a sub-agent, does the intersection rule hold?**

A sub-agent's effective write authority is the intersection of its own registered authority and its orchestrator's authority. Never additive.

```
Orchestrator authority:  {activity: {loyalty: [memory]}}
Sub-agent authority:     {activity: {loyalty: [memory, observability]}}
Effective authority:     {activity: {loyalty: [memory]}}
                         (intersection -- observability excluded because
                          orchestrator doesn't have it)
```

If the proposed write falls outside the effective authority, it is blocked.

**Check 4: Log all blocked writes.**

Every authority check failure is logged with: agent_id, attempted target (component, module), timestamp, and the specific check that failed. This log is the foundation for detecting patterns of unauthorized write attempts when behavioral monitoring is added later.

---

## Layer 2 -- Pre-Write Validation (basic checks)

Two content-level checks on writes that pass authority enforcement.

**Check 1: Content consistency**

Does this memory contradict an existing confirmed memory at the same or higher component level?

- Compare the proposed memory's content against existing confirmed memories in the same domain using semantic similarity.
- If a contradiction is detected: block the write, flag for human review, log the specific conflict.
- If no contradiction: proceed.

This is the simplest version of contradiction detection. It catches direct conflicts (new memory says X, existing confirmed memory says not-X). It does not catch subtle semantic drift or indirect contradictions -- those require the full behavioral monitoring system.

**Check 2: Evidence integrity**

Does the memory include at least one evidence link?

- If yes: write proceeds at the confidence level determined by the memory's reinforcement count and source diversity.
- If no: write proceeds but at `assumed` confidence only. Memories without evidence cannot be promoted above `assumed` until an evidence link is added.

This is a soft gate, not a hard block. Requiring evidence for every write would block legitimate observations that are difficult to link to a specific source record. The penalty is reduced confidence, not rejection.

---

## That's It

Two layers. Authority enforcement prevents unauthorized writes. Pre-write validation catches contradictions and flags unsupported claims. Everything else is deferred until the platform operates at a scale where these two layers are insufficient.

---

## What's Deferred

| Capability | Build When |
|-----------|-----------|
| **Full pre-write validation** (source diversity verification, authority chain coherence checks) | When write volume is high enough that simple contradiction detection misses coordinated manipulation |
| **Behavioral monitoring** (write rate spikes, confidence distribution shifts, semantic drift detection) | When agent volume reaches a level where individual human review of all writes is impractical |
| **Cross-agent influence tracing** (tracking which memories appear in agent query contexts and detecting bias chains) | When multiple agents are consuming each other's outputs and influence propagation becomes a real risk |
| **Memory Integrity Agent** | When behavioral monitoring is implemented -- the Integrity Agent is the dedicated observer that runs the monitoring |
| **Quarantine states and rollback procedures** | When contaminated memories need to be isolated without deletion -- requires the Memory Integrity Agent to identify scope |
| **Security classification and inheritance model** (high water mark across contributing data products, external agent classification) | When data products carry different sensitivity levels and memories derived from multiple sources need inherited classification |
| **Inter-enterprise protocol** (reference and attestation model for cross-organization memory linking) | When the platform operates across organizational boundaries |

---

## When to Add Adversarial Resilience

The trigger is not a calendar date. It is an operational threshold.

**Add behavioral monitoring when:** Agent volume reaches a level where a human cannot reasonably review all writes in a component within a business day. At that point, the audit log from Layer 1 (blocked write attempts) and the contradiction flags from Layer 2 are insufficient -- you need aggregate pattern detection to catch coordinated or subtle manipulation.

**Add the Memory Integrity Agent when:** Behavioral monitoring is implemented. The Integrity Agent is the dedicated observer that consumes write event streams, agent query logs, and the agent registry to produce integrity alerts. It does not write memories; it writes alerts for human review.

**Add quarantine and rollback when:** The platform has enough confirmed memories that contamination of one memory can propagate through reinforcement and influence chains to affect others. At that point, isolating a single memory is not enough -- you need scope identification (walking the memory graph) and coordinated rollback.

**Add security classification when:** The platform begins handling data products with materially different sensitivity levels (e.g., fraud signals vs. loyalty data), or when agents begin consuming external context where provenance cannot be verified at runtime.

The general principle: MVP security assumes a small number of agents, a manageable write volume, and human reviewers who can keep up. Each deferred capability addresses a specific failure mode that emerges as those assumptions stop holding.
