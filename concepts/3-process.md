# Process — Operational Design

> *How do we operate and how is that evolving?*

Process captures how the enterprise operates — both as intended (prescriptive) and as it actually happens (descriptive). The gap between the two is explicitly tracked. Process sits in the middle of the vertical cascade — shaped by [Intent](2-intent.md), reflected in [Activity](4-activity.md).

For how Process fits into the overall platform, see [Platform Overview](1-platform-overview.md).

---

## Categories

| Category | Examples |
|----------|----------|
| **Revenue operations** | Order-to-cash, quote-to-close, billing, revenue recognition |
| **Financial operations** | Close-the-books, accounts payable/receivable, audit preparation |
| **Service operations** | Incident resolution, change management, problem management |
| **People operations** | Onboarding, offboarding, performance review, compensation planning |
| **Product/Engineering** | Release management, incident response, technical debt management |

---

## Nature: Prescriptive + Descriptive

Every Process memory has two dimensions:

- **Prescriptive**: How the process *should* work, as defined by process owners and approved through governance. This is the "designed" version.
- **Descriptive**: How the process *actually* works, as observed through [Activity](4-activity.md) data products and process mining. This is the "lived" version.

The **gap** between prescriptive and descriptive is the most valuable signal in Process. It tells the organization where reality has diverged from intention — and whether that divergence is a problem to fix or an adaptation to formalize.

---

## Process Knowledge Growth Model

The prescriptive core is the formally governed definition of how a process should work. But a process that has been running for years accumulates a body of associated knowledge around it — knowledge that makes the prescriptive definition more useful, more complete, and more honest.

```
PROCESS (prescriptive core)
    |
    +---> Descriptive observations     how it actually runs day-to-day
    +---> Gap records                  where prescriptive and descriptive diverge
    +---> Tacit knowledge memories     what makes it work better in practice
    +---> Cultural memories            how it plays out with specific entities
    +---> Negative knowledge memories  what doesn't work, failure modes, cautionary patterns
```

The prescriptive core remains the governed, authority-approved definition. The surrounding knowledge grows organically — detected by pattern surfacing agents and validated by humans — and is attached to the process without replacing or diluting its formal definition.

### Tacit Knowledge Memories

Practices that consistently improve process outcomes but have never been written into the prescriptive definition. Detected by agents running across Activity, validated by process owners or domain experts.

**Example**: "Support resolutions where the agent checks loyalty tier before discussing compensation options achieve 23% higher satisfaction. This sequence is not prescribed but consistently outperforms the standard flow."

Once confirmed, these become descriptive memories attached to the process — enriching what agents and humans know about executing it well, without requiring a formal prescriptive change.

### Cultural Memories

Entity-specific knowledge about how a process plays out differently with particular customers, regions, or teams. Scoped to the entity, not the enterprise. Validated by account owners or regional leads.

**Example**: "The close-the-books process with APAC subsidiaries requires an informal pre-sign-off from regional finance leads before the formal submission. Processes that include this step early close 40% faster."

Cultural memories are process memories scoped to a specific entity. They do not change the prescriptive definition — they are adaptations the enterprise has learned to make for specific contexts.

### Negative Knowledge Memories

Knowledge about what does not work — failed approaches, cautionary patterns, and abandoned adaptations. Two distinct cases apply:

**Aligned negative knowledge** — the process itself is sound, but a particular approach within it consistently fails. This is a cautionary annotation for anyone executing the process.

> "Automated compensation offers sent to Platinum customers within 2 hours of an incident report consistently generate escalations rather than resolving them. Human-initiated contact is required first."

**Misaligned negative knowledge** — the process itself produces bad outcomes in specific conditions. This is not a cautionary note — it is evidence that the prescriptive definition has a failure mode.

> "The standard incident resolution process applied to infrastructure outages affecting more than 3 services consistently fails to contain the incident within the prescribed 4-hour window. The process does not account for cross-service dependency mapping."

Misaligned negative knowledge feeds directly into the gap detection mechanism. When enough evidence accumulates, it triggers a process owner review and potentially a prescriptive revision.

---

## Memory Valence

All process-associated memories carry a valence indicating whether the knowledge is positive (this helps) or negative (this harms or fails):

| Valence | Meaning |
|---------|---------|
| `positive` | This knowledge improves outcomes when applied |
| `negative` | This knowledge warns of failure modes or poor approaches |
| `neutral` | Observational — no directional outcome signal |

Valence is first-class because it shapes how agents consume process memories. An execution agent loading a process snapshot at task start receives not just the prescriptive definition and descriptive observations, but the full picture — including what is known not to work and under what conditions the process has historically failed.

---

## Negative Knowledge Escalation

When misaligned negative memories accumulate:

```
Negative memory (misaligned) created — starts as hypothesis
        |
        | reinforcement count crosses threshold
        v
Flagged as outcome gap — severity based on failure rate
        |
        | if pattern is systemic or high severity
        v
Process owner review triggered —
prescriptive definition may need boundary conditions,
contraindications, or a fork for specific contexts
        |
        | if pattern crosses multiple processes
        v
Consideration of whether this reflects
an Intent misalignment
```

---

## Gap Tracking

```
Prescriptive: Close-the-books in 3 business days
Descriptive:  Average 4.2 business days (last 6 months)
Gap:          1.2 days (40% overrun)
Root cause:   Manual reconciliation in APAC region (identified from Activity patterns)
Severity:     Medium (no regulatory impact, but delays downstream reporting)
Trend:        Worsening (was 3.8 days 12 months ago)
```

Gaps are not inherently negative. Some gaps reveal that the prescribed process is unrealistic, outdated, or missing a step that practitioners have organically added. The goal is visibility, not enforcement.

---

## Lifecycle

```
Prescriptive: Authored --> Approved --> Active --> [Gap detected] --> Under review
                                                --> Revised --> New version approved
                                                --> Superseded (old version archived)

Descriptive:  Observed --> Recorded --> [Matches prescriptive] --> Confirming
                                   --> [Diverges from prescriptive] --> Gap flagged
                                   --> [New pattern] --> Candidate for prescriptive update
                                   --> [Confidence decays below threshold] --> Stale candidate
                                                                               -> human review
```

- **Active curation**: Process owners maintain prescriptive definitions and review gaps on a regular cadence.
- **Version history**: Every prescriptive change is versioned. The evolution of a process tells a story — why was it changed, what gap was it addressing, who approved it.
- **Automatic gap detection**: When Activity patterns consistently diverge from Process prescriptive definitions, the system flags the gap. This is the primary feedback mechanism from [Activity](4-activity.md) to Process.
- **Exception catalog**: When exceptions are granted, they are stored as part of the process memory with full context, expiry, and review dates.

---

## Retention Principles

**Prescriptive definitions** do not decay. They version deliberately and are retired only when a newer approved version supersedes them. There is no time-based pruning of prescriptive Process memories.

**Descriptive observations, tacit/cultural/negative memories, and gap records** follow the standard decay model. Over time, without reinforcement, their confidence decreases. The key signals:

| Memory type | Stale signal | Review action |
|---|---|---|
| Descriptive observation | Confidence decays below threshold | Flagged to process owner; human decides whether to retire or seek fresh reinforcement |
| Gap record | Open and unreviewed beyond a reasonable window | Re-sweep for fresh evidence; process owner reviews |
| Tacit / cultural memory | Confidence decays below threshold | Flag to process owner or domain expert who validated it |
| Negative knowledge memory | Confidence decays below threshold | Flag to process owner — low-confidence negative knowledge is potentially more dangerous than useful |

No Process memory is retired automatically. Human review is required for every retirement decision.

**Intent change cascade:** When a related [Intent](2-intent.md) memory changes, Process memories may be flagged as directly contradictory or potentially inconsistent by the consistency sweep. These are handled through the working group mechanism described in the Intent change cascade.

---

## Process-Collaboration Interaction

When a Process gap is detected, the system can automatically create a [Collaboration](5-collaboration.md) memory advertising the need for cross-functional input on resolution. For example, if a gap in the close-the-books process is traced to manual reconciliation in APAC, a Collaboration request is generated linking the finance-ops process owner with APAC regional teams and any teams working on automation initiatives. This bridges the structured world of Process with the organic world of Collaboration.

---

## Governance

| Aspect | Detail |
|--------|--------|
| **Creation** | Process owners, domain leads — change management workflow with peer review |
| **Editing** | Process owner review. Descriptive updates have a lower bar than prescriptive changes |
| **Review cycle** | Quarterly, or on process changes, significant gap detection, regulatory changes |
| **Override authority** | Middle tier. Intent overrides Process; Process overrides Activity |
| **Audit** | Every change logged with who, when, why, and what changed |
