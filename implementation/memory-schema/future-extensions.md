# Future Memory Schema Extensions

The MVP memory record schema (see [mvp-memory-record.md](mvp-memory-record.md)) covers the essential fields needed to store, retrieve, govern, and evolve memories. This document specifies the schema extensions that become necessary as the platform matures and encounters specific operational triggers. Each extension is independent and should be implemented when its trigger condition is met, not before.

---

## Entity Origin Tracking

**Trigger condition**: Right-to-forget requests require nuance beyond retiring an entire memory. The platform needs to know whether a memory is derived from a single entity, a small cohort, or a population aggregate -- because the deletion semantics differ for each.

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `memory_origin` | enum | Yes (when enabled) | How many entities drove this memory: `entity_specific` \| `cohort_derived` \| `population_derived` |
| `contributing_entities` | array of entity references | Conditional | Entity references for `entity_specific` and `cohort_derived` memories. Absent for `population_derived`. |
| `entity_contribution_count` | integer | Yes (when enabled) | Count of distinct entities that contributed. Drives origin classification and promotion decisions. |
| `origin_interaction_refs` | array of references | No | Links to the specific agent interactions that produced this memory. Extends `evidence_links` with entity-interaction traceability. |

### The Three Origin Types

| Origin | Definition | Entity Linkage |
|--------|-----------|---------------|
| `entity_specific` | Memory derived from a single customer or partner interaction | Full entity reference(s) stored in `contributing_entities` |
| `cohort_derived` | Memory derived from a small group of entities, up to the configured promotion threshold | All contributing entity references stored |
| `population_derived` | Memory derived from a large aggregate exceeding the promotion threshold | No individual entity references -- `entity_contribution_count` only |

The promotion threshold is configurable per organization. Recommended default: **20 entities**.

### Population Promotion Event

When a cohort-derived memory's `entity_contribution_count` crosses the promotion threshold, a consolidation event fires:

```
BEFORE (cohort memory, threshold crossed):
  memory_id:              mem:loyalty-tier3-renewal
  memory_origin:          cohort_derived
  contributing_entities:  [customer:A, customer:B, ... customer:22]
  entity_contribution_count: 22
  status:                 confirmed

          ↓  promotion threshold crossed  ↓

AFTER:

  Retired record:
    status:               retired
    retirement_reason:    promoted_to_population
    promoted_to:          mem:loyalty-tier3-renewal-pop

  New population memory:
    memory_id:            mem:loyalty-tier3-renewal-pop
    memory_origin:        population_derived
    contributing_entities: (absent)
    entity_contribution_count: 22
    derived_from:         mem:loyalty-tier3-renewal
    status:               confirmed
```

The retired cohort memory is preserved in the audit trail with its entity links intact. The population memory carries the count but not the list. Future reinforcements accumulate on the population memory.

**Population memories are never demoted.** Once promoted, the deletion semantic applies only to contribution records in retired cohort memories -- the population memory itself is never reversed or deleted on the basis of a right-to-forget request.

### Right-to-Forget Semantics

| Customer's Situation | Deletion Action |
|---|---|
| Named in an active `entity_specific` memory | Memory retired |
| Named in an active `cohort_derived` memory | Memory retired; if other entities remain, a new cohort memory is created without this entity |
| Named in a `cohort_derived` memory already promoted (now retired) | Name cleared from retired record's `contributing_entities`. Population memory untouched. |
| Contributed to a `population_derived` memory | No action -- no individual reference exists. Population memory survives. |

Right-to-forget is always resolvable and bounded. No memory is unresolvable. The same model applies symmetrically to partner entities.

### Dependencies

- MVP memory record schema (core fields)
- Entity reference model in `scope_tags` (MVP)

---

## Security Classification

**Trigger condition**: Multi-tenant access control is required, or inter-enterprise sharing begins. The platform needs to assign and inherit security classification to govern who can read what and what can cross organizational boundaries.

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `security_classification` | enum | Yes (when enabled) | Inherited or declared security level for this memory. Governs access, sharing, and inter-enterprise eligibility. |
| `classification_sources` | array of objects | Yes (when enabled) | Which data products contributed and at what level -- audit trail for the assigned classification. Structure: `[{"data_product": "dp:customer-360", "level": "confidential"}, ...]` |
| `classification_inherited_from` | string | Conditional | The specific source that drove the high water mark. Absent for externally-declared classifications. |

### Two Classification Mechanisms

**Mechanism 1 -- In-database agents (high water mark inheritance)**

Agents whose context comes entirely from domain data products inherit classification at runtime. The effective classification is the **high water mark** across all contributing data products:

```
dp:customer-360  →  Confidential
dp:fraud-signals →  Restricted
dp:loyalty       →  Internal

Memory classification: Restricted  ← maximum of all sources
```

The `classification_sources` field records each contributing data product and its level, providing a full audit trail for why the classification was assigned.

When a data product's classification is later upgraded, all memories that list it in `classification_sources` can be identified and re-evaluated. When downgraded, memories derived solely from that data product become candidates for declassification review.

**Mechanism 2 -- External-context agents (declared classification)**

Agents whose context comes from outside the database (APIs, documents, web, tool calls) cannot have classification inferred at runtime. These agents declare their classification at development time as part of agent registration.

Default posture for external agents is **elevated** -- higher than the baseline classification for most in-database agents. An unknown agent's context provenance is opaque. Classifying its outputs conservatively is correct.

Classification reduction for external agents is a deliberate governance act:

```
New external agent (unknown)          →  Default: HIGH classification
  ↓  governance review, audited track record
Better understood agent               →  Classification reduction possible
  ↓  established, well-scoped, proven
Well-known agent                      →  Classification reflects actual context
```

Reduction requires sign-off from an authority of appropriate level. The `classification_history` field retains all prior levels and who approved each change.

**Hybrid agents** -- drawing from both in-database data products and external sources -- apply the high water mark across both mechanisms. The inherited classification from data products and the declared classification for external context are compared; the higher of the two governs.

### Boundary Floor Interaction

The boundary role (from `scope_tags.boundary`) sets a minimum classification level for a memory, independent of what is inherited from source data products. The effective classification is the maximum of the boundary floor and the inherited classification. A `corporate` memory derived from a low-classification data product is still classified at the corporate floor.

### Dependencies

- MVP memory record schema (core fields)
- Boundary dimension in `scope_tags` (MVP)
- Agent registry with `declared_classification` field (future agent registry extension)

---

## Cross-Enterprise Protocol Fields

**Trigger condition**: Bilateral enterprise partnerships require linked memories across organizational boundaries. Agents from two enterprises interact at the boundary -- supplier commitments, negotiated agreements, SLA breach resolutions -- and both sides need memory of what happened.

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `cross_enterprise_protocol` | boolean | Yes (when enabled) | Whether this memory participates in the inter-enterprise memory protocol |
| `counterpart_enterprise` | string | Conditional | Identifier of the partner enterprise. Required when `cross_enterprise_protocol` is true. |
| `counterpart_memory_ref` | string | Conditional | Reference ID linking to the other party's corresponding memory in their system. |
| `attestation_state` | enum | Conditional | `pending_counterpart` \| `agreed` \| `disputed` \| `unlinked` \| `resolved_with_divergence` |
| `attested_by` | string | Conditional | Who attested on our side. |
| `attested_at` | timestamp | Conditional | When attestation was recorded. |
| `dispute_reason` | text | Conditional | If disputed -- what the material difference is. |
| `dispute_escalation_level` | enum | Conditional | Which component level the dispute escalated to: `activity` \| `process` \| `intent` |
| `partnership_ref` | string | Conditional | Which bilateral agreement governs this memory. |

### Reference Format

When Enterprise A creates a memory of a boundary event and invites Enterprise B to link:

| Reference Field | Description | Example |
|---|---|---|
| `memory_ref_id` | Unique identifier for this reference | `ref:teradata-acme-20260410-001` |
| `originating_enterprise` | Enterprise A's identifier | `enterprise:teradata` |
| `event_type` | Class of boundary event | `commitment` \| `agreement` \| `incident` \| `escalation` \| `resolution` |
| `event_date` | When the boundary event occurred | `2026-04-10` |
| `invitation_expires` | When the invitation to link lapses | `2026-05-10` |

The reference contains no memory content. Enterprise B creates their own memory independently, then links it using the reference ID.

### Attestation State Machine

```
Enterprise A creates memory, shares reference  →  pending_counterpart
  ↓  Enterprise B creates and links their memory
Both parties attest to their own memory         →  agreed
  ↓  either party updates their memory
                                                →  pending_counterpart  (resets -- other party must re-attest)
  ↓  Enterprise B flags material difference
                                                →  disputed  (surfaces for human review on both sides)
  ↓  invitation expires with no response
                                                →  unlinked  (Enterprise A's memory stands; no counterpart)
```

`unlinked` is a meaningful state -- it records that a boundary event was logged by one party and the other did not acknowledge it. This is itself institutional knowledge about the relationship.

### Resolution Outcomes

| Outcome | Meaning |
|---|---|
| `agreed` | Both parties updated their memories to reflect a mutually accepted version. Both re-attested. |
| `resolved_with_divergence` | Both parties' memories legitimately represent their own perspective. Neither is retracted. Both are attested as "our view." The dispute is closed without a single convergent record. |

### Governance and Escalation

Cross-enterprise memories require **Process-level authority** for attestation -- not an open employee. When a dispute is raised, it escalates by one layer above the component level of the disputed memory:

| Disputed Memory Component | Dispute Escalates To |
|---|---|
| Activity | Process-level authority on both sides |
| Process | Intent-level authority (executive) on both sides |

### Partnership Records and Lifecycle

Every cross-enterprise memory is linked to a `partnership_ref`.

- While partnership is active: new cross-enterprise memories can be created and linked
- When partnership ends: existing memories preserved, `partnership_ref` marked closed, no new memories can be created under it
- Cross-reference links in existing memories remain intact -- historical references to a closed partnership, not broken links

### Dependencies

- MVP memory record schema (core fields)
- Security classification extension (above) -- classification is the primary gate for inter-enterprise sharing
- Entity origin tracking extension (above) -- external relationship memories follow the entity memory model
- Dispute Resolution Agent Team (see future-governance-agents.md)

---

## Anonymous Contribution

**Trigger condition**: The platform needs a pathway for unattributed knowledge surfacing. Process workarounds, politically sensitive failure modes, and cultural norms that are uncomfortable to name directly are real signals that will not surface through attributed channels.

### Provenance Extension

Add `anonymous_contribution` to the `provenance` enum. When this provenance is set:

- No author link is stored -- not in the memory, not in the audit trail
- The memory is submitted through a dedicated channel that does not capture or record identity

### Decay Modifier

Anonymous memories decay at **3x** the standard rate:

```
Anonymous decay modifier:  decay_rate × 3.0
                           (applied while memory's only provenance is anonymous_contribution)

Effect:
  reinforcement_count 1-5:   ~70 days attributed  →  ~23 days anonymous
  reinforcement_count 6-20:  ~230 days attributed →  ~77 days anonymous
```

Without corroboration arriving within approximately 90 days, an anonymous memory's `effective_confidence` falls below 0.1 and becomes a stale candidate -- effectively self-retiring without a governance decision.

### Transition to Attributed Corroboration

When an attributed source independently reinforces an anonymous memory -- through pattern surfacing agent detection, another employee's named observation, or consolidation agent promotion -- the decay modifier is removed. Standard decay rates apply from that point forward. The anonymous origin is preserved in the evidence chain; subsequent reinforcement is attributed.

### Validation Constraint

**Anonymous signal alone cannot yield `confirmed` institutional knowledge.** At least one attributed human validation is required for a `pattern` to `confirmed` transition, regardless of how many anonymous reinforcements have accumulated.

### Rate Limiting

Anonymous submissions are rate-limited per channel per 24-hour window (configurable). Submissions that arrive when the rate limit is reached are queued rather than discarded -- processed in the next available window.

The Memory Integrity Agent monitors anonymous submission rate and flags anomalous volumes for human review, even when individual submissions pass content consistency checks.

### Dependencies

- MVP memory record schema (core fields)
- Numeric confidence model (below) -- for decay calculations
- Memory Integrity Agent (see future-governance-agents.md) -- for rate monitoring

---

## Numeric Confidence Model

**Trigger condition**: Memory volume justifies scoring over categories. The MVP categorical confidence (`assumed` / `anecdotal` / `evidence_backed`) becomes insufficient when the platform needs to make fine-grained promotion, decay, and governance automation decisions.

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `confidence_score` | float (0.0 - 1.0) | Yes (when enabled) | Numeric confidence. Partly derived from reinforcement count and source diversity. |
| `decay_rate` | float (per day) | Yes (when enabled) | Rate at which confidence decays without reinforcement. Inversely related to reinforcement strength. |

### Confidence Scoring

Confidence is not linear with observation count. Early reinforcements carry more weight:

```
reinforcement_count:    1     5     10    20    50    100
base_confidence:       0.20  0.50  0.65  0.78  0.88  0.93
```

Base confidence is modified by **source diversity** -- a multiplier reflecting how many distinct contexts produced the observations:

| Context | Diversity Multiplier |
|---------|---------------------|
| Same agent, same customer, repeated interactions | 0.6 |
| Different agents, same customer | 0.8 |
| Different agents, different customers | 1.0 |
| Different agent classes, different domains | 1.2 |

```
final_confidence_score = base_confidence × diversity_multiplier
                         (capped at 1.0)
```

### Confidence Tier Mapping

The existing categorical labels map to score ranges:

| Label | Score Range | Meaning |
|-------|-------------|---------|
| `assumed` | 0.0 - 0.35 | Inferred, single or low-diversity observation |
| `anecdotal` | 0.35 - 0.65 | Observed but not yet confirmed across contexts |
| `evidence_backed` | 0.65 - 1.0 | Confirmed across multiple independent contexts |

### Decay Model

Memories decay over time without reinforcement:

```
effective_confidence(t) = confidence_score × e^(-decay_rate × days_since_reinforced)
```

Decay rates by reinforcement band:

| reinforcement_count | decay_rate (per day) | Half-life |
|--------------------|---------------------|-----------|
| 1 - 5 | 0.010 | ~70 days |
| 6 - 20 | 0.003 | ~230 days |
| 21 - 50 | 0.001 | ~690 days |
| 50+ | 0.0003 | ~6 years |

**Intent memories have no decay** -- governed by deliberate review cycles, not observation frequency.

**Collaboration memories decay at a fixed standard rate** regardless of reinforcement -- they are living documents, not knowledge claims.

### Promotion Triggers

| Threshold | Trigger |
|-----------|---------|
| `reinforcement_count` crosses 10, diversity >= 0.8 | Memory flagged as candidate for Process prescriptive review |
| `reinforcement_count` crosses 30, diversity >= 1.0 | Memory escalated to Process owner for consideration as a formal process update |
| Multiple related memories all cross 20 | Pattern cluster flagged for Intent alignment review |

### Clustering Pipeline

The strength model is fed by a two-stage clustering pipeline that prevents duplicate memory creation under high agent volume:

```
Stage 1 -- mem0 (pre-consolidation)
  Task completion events collected within a time window
  Semantic similarity clustering across task contexts
  Output: clustered signals with observation counts, not raw events

         ↓

Stage 2 -- Teradata (match against existing memories)
  Vector similarity matching of clustered signals against existing memory embeddings
  Match found  → reinforce existing memory (update count, recalculate confidence, update decay)
  No match     → create new memory (reinforcement_count = cluster size)
  Near match   → create related memory with link to parent, flag for human review
```

Consolidation agents receive clustered, deduplicated signals -- not raw task contexts. A cluster of 32 similar observations produces a single reinforcement event with `observation_count: 32`, not 32 separate write operations.

### Dependencies

- MVP memory record schema (core fields, especially `reinforcement_count` and `last_reinforced_at`)
- MVP consolidation agents (Class 2) -- for the clustering pipeline

---

## Ontology Fields

**Trigger condition**: Cross-domain agent reasoning needs conceptual equivalence. The Search module can find similar-sounding records; the Semantic module with an ontology can find conceptually equivalent ones. The difference matters when an agent needs to understand that `dp:loyalty`'s `customer_tier` is the same business concept as `dp:customer-360`'s `relationship_segment`.

### Architecture: Federated Domain Ontologies

Each Activity data product's Semantic module contains a domain ontology. A shared **upper ontology** provides the common vocabulary that all domain ontologies inherit from.

### The Upper Ontology

Minimal shared vocabulary. Not a comprehensive enterprise data model -- a small, stable set of foundational concepts.

**Core entity types:**

| Concept | Definition |
|---|---|
| `Entity` | Any distinct thing the enterprise tracks -- customer, product, team, region, process, agent |
| `Event` | A discrete occurrence in time -- transaction, interaction, decision, change |
| `Relationship` | A typed connection between two entities |
| `Time` | A temporal reference -- point in time, interval, period |
| `Status` | A lifecycle state of an entity or event |

**Core relationship types:**

| Relationship | Meaning |
|---|---|
| `is-a` | Class membership / type hierarchy |
| `has-part` | Composition |
| `participates-in` | Entity involvement in an event |
| `precedes` | Temporal ordering |
| `is-equivalent-to` | Cross-domain concept equivalence -- the alignment relationship |

**Platform-native concepts:**

| Concept | Definition |
|---|---|
| `DataProduct` | An Activity data product implementing the six-module architecture |
| `Memory` | A platform memory record (any component) |
| `Agent` | A registered platform agent |
| `Process` | A Process component process definition |

Upper ontology owned and versioned by the **platform governance team**. Changes require cross-team review and formal versioning.

### Domain Ontology Structure

Each data product's Semantic module specifies:

- **Classes** -- the business entity types in this domain (`Customer`, `LoyaltyTier`, `Transaction`, `RedemptionEvent`)
- **Properties** -- attributes of those classes (`Customer.tier`, `Transaction.amount`)
- **Relationships** -- typed connections between classes (`Customer participates-in Transaction`)
- **Upper ontology mappings** -- which upper ontology concepts each class specializes (`Customer is-a upper:Entity`)
- **Cross-domain alignment declarations** -- explicit `is-equivalent-to` mappings to concepts in other data products, once governance-approved

**Format:** JSON-LD -- human-readable, natively compatible with the Semantic module's structured metadata. The upper ontology's concept hierarchy is expressed using **SKOS** (Simple Knowledge Organization System), embedded within the JSON-LD structure.

Domain ontologies are owned by their data product teams and evolve through the standard data product deployment lifecycle.

### Cross-Domain Alignment

Cross-domain alignment establishes `is-equivalent-to` mappings between concepts in different data products. **Alignment is human governance-led.** No agent establishes alignment declarations.

```
Domain team identifies potential cross-domain equivalence
        |
        v
Cross-domain ontology alignment working group convened
(Collaboration working group mechanism)
Participants: proposing domain team + target domain team +
             platform governance representative
        |
        v
Working group reviews proposed equivalence:
  - Does it hold across all use cases, or only in specific contexts?
  - What are the edge cases where the concepts diverge?
        |
        +---> Approved → is-equivalent-to declaration added to both
        |                data products' domain ontologies
        |
        +---> Scoped  → equivalence holds for defined use cases only
        |                Scope documented in the declaration
        |
        +---> Rejected → working group memory archived with rationale
```

Approved equivalences are recorded in a **cross-domain alignment registry** -- a queryable index maintained by the platform governance team.

### Ownership Summary

| Ontology Layer | Owner | Change Process |
|---|---|---|
| Upper ontology | Platform governance team | Formal versioning; cross-team review required; very stable |
| Domain ontology | Data product team | Data product deployment lifecycle |
| Cross-domain alignment declarations | Joint: proposing team + target team + platform governance | Alignment working group; registry maintained by platform governance |

### Path Toward Intent-Level Ontology

The strategic path is toward an Intent-level enterprise ontology (Option C) that all components inherit from:

```
Option C (future):
  Intent-level enterprise ontology
  "What does 'customer', 'relationship', 'quality' mean to this enterprise?"
          |
          | inherited by
          v
  Upper ontology (unchanged)
          |
          | inherited by
          v
  Domain ontologies (unchanged)
```

**Trigger conditions for Option C:**
- Cross-domain alignment under federated model becomes expensive enough that bilateral equivalences are harder to maintain than a shared vocabulary
- Enterprise foundational concepts are stable enough to formalize at Intent level
- The Memory as Cognition workstream becomes active -- Option C is a prerequisite

### Dependencies

- MVP memory record schema (core fields)
- Activity data products with Semantic modules (MVP)
- Collaboration working group mechanism (MVP) -- for alignment governance
