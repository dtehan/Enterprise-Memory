# Future: Advanced Confidence and Decay Model

The MVP strength model uses categorical confidence labels (assumed, anecdotal, evidence_backed) and simple reinforcement counting. The advanced model replaces these with a numeric confidence score, logarithmic scaling, source diversity multipliers, exponential decay, and promotion triggers -- making memory strength a continuous, calculable quantity that drives governance automation.

---

## Confidence Scoring

### Logarithmic Base Confidence Curve

Confidence is not linear with observation count. Early reinforcements carry more weight than later ones -- the difference between 1 and 5 observations is significant; between 95 and 100 it is not.

| Reinforcement Count | Base Confidence |
|---------------------|-----------------|
| 1 | 0.20 |
| 5 | 0.50 |
| 10 | 0.65 |
| 20 | 0.78 |
| 50 | 0.88 |
| 100 | 0.93 |

### Source Diversity Multiplier

Base confidence is modified by a four-tier source diversity multiplier reflecting how many distinct contexts produced the observations:

| Context | Diversity Multiplier |
|---------|---------------------|
| Same agent, same customer, repeated interactions | 0.6 |
| Different agents, same customer | 0.8 |
| Different agents, different customers | 1.0 |
| Different agent classes, different domains | 1.2 |

A memory reinforced 10 times by the same agent on the same customer is weaker than one reinforced 10 times across different agents and customers. The platform weights distinct contexts, not raw count.

### Final Confidence Formula

```
final_confidence = base_confidence x diversity_multiplier
                   (capped at 1.0)
```

### Confidence Tier Mapping

The existing categorical confidence labels map to score ranges:

| Label | Score Range | Meaning |
|-------|-------------|---------|
| `assumed` | 0.0 - 0.35 | Inferred, single or low-diversity observation |
| `anecdotal` | 0.35 - 0.65 | Observed but not yet confirmed across contexts |
| `evidence_backed` | 0.65 - 1.0 | Confirmed across multiple independent contexts |

---

## Decay Model

Memories decay over time without reinforcement. The decay rate is inversely related to reinforcement strength -- a strongly reinforced memory decays far more slowly than one observed once.

### Decay Formula

```
effective_confidence(t) = confidence_score x e^(-decay_rate x days_since_reinforced)
```

### Decay Rates by Reinforcement Band

| Reinforcement Count | Decay Rate (per day) | Half-Life |
|--------------------|---------------------|-----------|
| 1 - 5 | 0.010 | ~70 days |
| 6 - 20 | 0.003 | ~230 days |
| 21 - 50 | 0.001 | ~690 days |
| 50+ | 0.0003 | ~6 years |

### Component-Specific Decay Rules

- **Intent**: No decay. Intent memories are governed by deliberate review cycles, not observation frequency.
- **Collaboration**: Fixed standard decay rate regardless of reinforcement. Collaboration memories are living documents, not knowledge claims.

---

## Promotion Triggers

Reinforcement count drives promotion decisions up the cascade:

| Threshold | Trigger |
|-----------|---------|
| `reinforcement_count` crosses 10, diversity >= 0.8 | Memory flagged as candidate for Process prescriptive review |
| `reinforcement_count` crosses 30, diversity >= 1.0 | Memory escalated to Process owner for consideration as a formal process update |
| Multiple related memories all cross 20 | Pattern cluster flagged for Intent alignment review |

These thresholds are governed by the governance automation model. At Tier 1, promotions that meet the confidence gate execute automatically with audit trail only. At Tier 2, the Memory Integrity Agent monitors for anomalies. Only pattern clusters flagged for Intent alignment review require human approval (Tier 3).

---

## Two-Stage Clustering Pipeline

The strength model is fed by a two-stage clustering pipeline that prevents duplicate memory creation under high agent volume.

### Stage 1 -- mem0 (Pre-Consolidation)

Task completion events are collected within a time window. Semantic similarity clustering groups related observations across task contexts. The output is clustered signals with observation counts -- not raw events.

A cluster of 32 similar observations produces a single reinforcement event with `observation_count: 32`, not 32 separate write operations. Consolidation agents receive clustered, deduplicated signals.

### Stage 2 -- Teradata (Match Against Existing Memories)

Vector similarity matching of clustered signals against existing memory embeddings:

| Match Result | Action |
|---|---|
| **Match found** | Reinforce existing memory: update count, recalculate confidence, update decay |
| **No match** | Create new memory with `reinforcement_count` equal to cluster size |
| **Near match** | Create related memory with link to parent, flag for human review |

---

## Memory-to-Prompt Consolidation

When an agent accumulates enough confirmed behavioral guidance memories -- consistent, high-confidence, human-validated observations about how the agent should behave -- those memories become candidates for promotion into the agent's system prompt.

This is a different kind of promotion from working memory to Activity consolidation. It does not elevate a memory to a higher component. It graduates knowledge from something the agent retrieves to something the agent *is*. Once promoted, the behavioral principle is no longer a lookup -- it is a prior.

### Promotion Criteria

All of the following must hold before a cluster is a valid candidate:

- All source memories are at `confirmed` validation status
- `reinforcement_count` >= 10 across the cluster (configurable per agent class)
- Source diversity multiplier >= 1.0 -- observations came from genuinely independent contexts
- Semantic convergence -- a human reviewer can articulate a single behavioral principle that subsumes the cluster
- The cluster is specific to one registered agent -- behavioral guidance for Agent X cannot be promoted into Agent Y's prompt

### Promotion Workflow

```
Memory Curation Agent identifies cluster meeting promotion criteria
        |
        v
Alert surfaced to agent's owning team
        |
        v
Owning team review: does this cluster warrant prompt promotion?
        |
        +--> No  -->  Alert closed. Memories remain in the runtime store.
        |
        +--> Yes -->  Owning team drafts updated prompt language
                      incorporating the behavioral principle
                         |
                         v
                      Governance sign-off
                      (same authority level as agent registration)
                         |
                         v
                      New agent version registered in the agent registry
                      (prompt_version incremented; prior prompt preserved)
                         |
                         v
                      Source memories retired:
                        retirement_reason: promoted_to_prompt
                        promoted_to_agent_version: [new agent version ID]
                      (content preserved in audit trail)
```

### Rollback

If a promoted behavioral principle turns out to be incorrect or harmful:

1. Cut a new agent version with the principle removed from the prompt
2. Register the new version in the agent registry; prior version preserved with its full change history
3. Original source memories remain in the audit trail under `retired / promoted_to_prompt` -- available for re-examination by the owning team, but not automatically restored to the active memory store
4. If the principle was genuinely wrong, the owning team may create a **negative knowledge memory** documenting the failure -- so the error becomes institutional knowledge rather than disappearing on rollback

---

## Depends On

- **Numeric confidence on memory record** -- the memory schema must carry `confidence_score` as a first-class numeric field (0.0 to 1.0), `reinforcement_count` as an integer, and `decay_rate` as a per-day float. Without these fields, the model has no data to operate on.
- **Clustering infrastructure** -- the two-stage pipeline requires semantic similarity clustering in mem0 (Stage 1) and vector similarity matching against existing memory embeddings in Teradata (Stage 2). Without this infrastructure, every task observation becomes a separate write operation and duplicate memories proliferate.
