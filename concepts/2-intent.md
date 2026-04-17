# Intent — Strategic Identity

> *Who are we and what do we stand for?*

Intent is the enterprise's identity, values, strategic objectives, tradeoff logic, and non-negotiable boundaries. This is the "why" behind everything the organization does. Intent sits at the top of the vertical cascade — it shapes [Process](3-process.md), which is reflected in [Activity](4-activity.md).

For how Intent fits into the overall platform, see [Platform Overview](1-platform-overview.md).

---

## Categories

| Category | What it captures | Stability |
|----------|-----------------|-----------|
| **Identity** | Who the organization is, its mission, its differentiators | Very stable (years) |
| **Values** | What the organization believes in and how it behaves | Stable (years) |
| **Corporate Objectives** | What the organization is trying to achieve in a given period | Moderately stable (quarters to years) |
| **Tradeoff Logic** | How the organization resolves competing priorities | Stable but context-dependent |
| **Red Lines** | Absolute constraints that are never crossed | Very stable (until explicitly revoked) |

---

## Examples

**Identity**: "We are a customer-first enterprise software company. Our competitive advantage is deep domain expertise and long-term customer partnerships."

**Values**: "We value transparency with customers, even when the news is bad. We believe that trust is built through honesty, not spin."

**Corporate Objectives**: "FY2026: Expand into APAC with three anchor customers while maintaining 95%+ retention in existing markets."

**Tradeoff Logic**: "When speed and quality conflict, default to quality unless a customer SLA is at risk. When growth and profitability conflict, prioritize growth in new markets and profitability in established ones."

**Red Lines**: "We will never sell customer data to third parties. We will not enter markets that require compromising our data residency commitments. We will not reduce headcount below the minimum required for 24/7 support coverage."

---

## Lifecycle

```
Drafted --> Under review --> Ratified --> Active --> [Strategic shift] --> Under review
                                                --> Superseded --> Archived (never deleted)
```

- **Deliberate change**: Intent memories change slowly and intentionally. A new corporate objective or a shift in tradeoff logic is a significant event that cascades through [Process](3-process.md) and [Activity](4-activity.md).
- **Versioned, never deleted**: When an intent is superseded, the prior version is archived with full context. This creates an institutional memory of *why* the organization's direction changed over time.
- **Requires explicit authority**: Unlike [Collaboration](5-collaboration.md) memories (which anyone can create) or [Process](3-process.md) memories (which process owners manage), Intent memories require executive or board-level authority to create or modify.
- **Review cadence**: Intent memories are formally reviewed annually or whenever a major strategic shift occurs. Between reviews, they are treated as stable constraints.

Intent memories have no staleness signal driven by time or decay. The only retirement paths are:
- **Superseded** — an explicit newer Intent memory replaces it (authority chain required)
- **Revoked** — explicitly withdrawn by the ratifying authority (rare; requires the same authority as creation)

---

## Intent Change Cascade

When an Intent memory is ratified, updated, or superseded, a consistency sweep runs automatically before the change is considered complete. The sweep identifies downstream memories that may be inconsistent with the new Intent.

```
Intent memory ratified / superseded
        |
        v
Consistency sweep runs
  - Scans Process memories referencing this Intent
  - Scans Activity data products whose memories reference this Intent
  - Scores each as: directly contradicts | potentially inconsistent |
                     aligned | unrelated
        |
        v
Working group created
  - Participants: Process owners of flagged processes,
                  data product leads for flagged Activity DPs,
                  human authority who ratified the Intent change
  - Mandate: review flagged memories, coordinate updates through
             normal Process and Activity governance pathways
        |
        v
Working group proceeds -> updates made through standard modification workflows
        |
        v
Working group closed with sign-off from ratifying authority
  -> Record archived as institutional memory
     of how this Intent change was processed
```

The cascade does not bypass governance. Process updates require Process owner review; Activity changes go through data product governance. The working group coordinates the response — it has no authority to modify memories directly.

---

## Governance

| Aspect | Detail |
|--------|--------|
| **Creation** | Executive leadership, board — formal drafting, review, and ratification |
| **Editing** | Same authority as creation. A strategic intent cannot be quietly modified |
| **Review cycle** | Annually, or on strategic shifts, leadership changes, M&A events |
| **Override authority** | Highest. Intent overrides Process, which overrides Activity |
| **Audit** | Every change logged with who, when, why, and what changed |
