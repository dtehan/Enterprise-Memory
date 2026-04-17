# Future: Entity Origin and Population Promotion

When an agent interacts with a customer or draws from a domain data product containing customer or partner data, any resulting memory is tagged with its entity origin. This enables customer- and partner-level memory management, including right-to-forget compliance. The population promotion model defines how memories transition from entity-linked to aggregate as the number of contributing entities grows.

---

## Three Origin Types

Every memory that involves entity data carries an origin classification:

| Origin | Definition | Entity Linkage |
|--------|-----------|---------------|
| `entity_specific` | Memory derived from a single customer or partner interaction | Full entity reference(s) stored in `contributing_entities` |
| `cohort_derived` | Memory derived from a small group of entities, up to the configured promotion threshold | All contributing entity references stored |
| `population_derived` | Memory derived from a large aggregate exceeding the promotion threshold | No individual entity references -- `entity_contribution_count` only |

### Entity Contribution Count

Every entity-linked memory tracks the count of distinct entities that contributed to it via the `entity_contribution_count` field. This count drives origin classification and promotion decisions. It is a first-class field on the memory record, not derived at query time.

---

## Population Promotion Event

When a cohort-derived memory's `entity_contribution_count` crosses the promotion threshold (configurable per organization, recommended default: **20 entities**), a consolidation event fires.

### Mechanics

```
BEFORE (cohort memory, threshold crossed):
  memory_id:              mem:loyalty-tier3-renewal
  memory_origin:          cohort_derived
  contributing_entities:  [customer:A, customer:B, ... customer:22]
  entity_contribution_count: 22
  status:                 confirmed

          |  promotion threshold crossed  |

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

### Key Properties

- The **retired cohort record is preserved** in the audit trail with its entity links intact. This is not deletion -- it is retirement with full provenance.
- The **population memory carries the count but not the list**. No individual entity references cross the promotion boundary.
- **Future reinforcements accumulate on the population memory.** Once promoted, the population memory is the active record. New entity interactions that match this pattern reinforce the population memory and increment its `entity_contribution_count`.
- **Population memories are never demoted.** Once promoted, the deletion semantic applies only to contribution records in retired cohort memories -- the population memory itself is never reversed or deleted on the basis of a right-to-forget request. Population memories contain no individual signal; this is the basis for that policy.

---

## Right-to-Forget Semantics

Right-to-forget is always resolvable and bounded. No memory is unresolvable. The same model applies symmetrically to partner entities.

### Deletion Actions by Situation

| Customer's Situation | Deletion Action |
|---|---|
| Named in an active `entity_specific` memory | Memory retired. `retirement_reason: right_to_forget`. |
| Named in an active `cohort_derived` memory | Entity reference cleared from `contributing_entities`. If other entities remain, the memory continues with updated count. If none remain, the memory is retired. |
| Named in a `cohort_derived` memory already promoted (now retired) | Name cleared from retired record's `contributing_entities`. Population memory untouched. |
| Contributed to a `population_derived` memory | No action -- no individual reference exists. Population memory survives. |

### How Each Case Works

**entity_specific**: The simplest case. One entity, one memory. The memory is retired with `retirement_reason: right_to_forget`. The content remains in the audit trail but is no longer surfaced to agents.

**cohort_derived (active)**: The entity's reference is cleared from `contributing_entities` and `entity_contribution_count` is decremented. If other entities remain, the memory continues -- the insight is not solely attributable to the departing entity. If clearing this entity leaves zero contributors, the memory is retired entirely.

**cohort_derived (already promoted to population, now retired)**: The entity's name is cleared from the retired cohort record's `contributing_entities`. The population memory is untouched because it carries no individual references. The retired record's audit trail notes the erasure event.

**population_derived**: No action is required or possible. The population memory contains no individual signal -- no entity reference exists to clear. This is the design intent: population promotion creates a privacy boundary that right-to-forget requests cannot and need not cross.

---

## Interaction with the Confidence Model

Population promotion interacts with the advanced confidence model:

- The promoted population memory inherits the confidence score and reinforcement count from the retired cohort memory
- Decay continues from the last reinforcement date -- promotion does not reset the decay clock
- Future reinforcements on the population memory follow the standard confidence scoring: `base_confidence x diversity_multiplier`
- The diversity multiplier for population memories is typically high (1.0 or 1.2) because the contributing entities span different customers/domains by definition

---

## Depends On

- **Entity tagging (MVP)** -- entity origin tracking requires that every memory involving entity data is tagged with `contributing_entities` and `entity_contribution_count` at write time. This is an MVP requirement. Without entity tagging, population promotion has no data to operate on, and right-to-forget requests cannot be reliably resolved.
- **Numeric confidence model** -- population promotion events are monitored under Tier 2 of the governance automation model. The confidence score, decay rate, and reinforcement count on the promoted memory all depend on the advanced confidence infrastructure.
