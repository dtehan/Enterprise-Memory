# Collaboration — Organic Evolution

> *Who should be working together, and on what?*

Collaboration is the platform's internal visibility and connection layer. Its job is to make work discoverable — so that people, teams, and agents working on related problems find each other before duplicating effort, and so that capabilities and expertise are visible to anyone who needs them.

Collaboration operates alongside the vertical cascade (Intent → Process → Activity) as a parallel layer. It captures how the enterprise evolves through connections that formal processes cannot anticipate or mandate.

**Scope**: Collaboration is internal to the enterprise. External relationship memories (customer, partner, supplier) are governed by the entity memory model and inter-enterprise protocol in the platform overview — they carry Process-level authority requirements that are incompatible with Collaboration's low-friction model.

---

## Purpose

Collaboration exists because the right connections rarely form by themselves. Value is created when two teams working on related problems find each other, when a team seeking a capability discovers someone who has it, when an agent detects overlap that no individual could see across the full organizational landscape.

Anyone with something to offer or something they need can publish that interest. Agents continuously scan for alignment across all published interests and surface connection opportunities. Humans decide which connections to act on.

The mechanism is simple: **publish → detect → connect → act**.

---

## Categories

| Category | What it captures |
|----------|-----------------|
| **Work-in-Progress** | What teams, individuals, or agents are currently working on — expected timelines, domains involved, data products being used or built |
| **Skill/Domain Advertisement** | What capabilities and expertise exist across the organization — teams or individuals available for a domain or technology |
| **Collaboration Request** | Explicit requests for help, partnership proposals, or calls for expertise — directed at the organization broadly or at specific teams |
| **Shared Context Artifact** | Documents, models, datasets, or insights that multiple teams have agreed to share and co-maintain |
| **Agent-Suggested Connection** | Connections identified by agents based on overlap detection across work-in-progress items, skill matches, data product usage patterns, or other alignment signals |

All five categories share the same governance profile: low friction creation, participant-managed, no approval workflow. This is deliberate — the value of Collaboration comes from visibility, and visibility requires low barriers.

---

## Examples

**Work-in-Progress**: "The APAC analytics team is building a customer churn prediction model using the Loyalty data product. Expected completion: Q2 2026. Skills involved: ML engineering, Teradata SQL, customer segmentation. Aligned to Intent: APAC expansion FY2026."

**Skill/Domain Advertisement**: "The fraud detection team has deep expertise in anomaly detection and real-time scoring on Teradata VantageCloud. Available for cross-team consultation."

**Collaboration Request**: "The customer success team needs help building a health score feature. Looking for data engineering support and access to the Customer 360 data product."

**Agent-Suggested Connection**: "Similarity detected: Team A (APAC analytics) and Team B (EMEA customer intelligence) are both building customer segmentation models independently. Recommended action: coordinate on shared feature engineering."

---

## Lifecycle

```
Proposed --> Active --> [Producing results] --> Active (outcomes updated)
                    --> [Stalled] --> Paused --> [Resumed] --> Active
                    --> [Complete] --> Completed --> Archived
                    --> [No longer relevant] --> Dissolved --> Archived

Agent suggestion:
Created --> [Human accepts] --> Converted to active collaboration
        --> [Human rejects] --> Archived with rejection reason
        --> [Auto-expire window passes] --> Auto-expired --> Archived
```

- **Low friction creation**: Anyone in the organization can create a Collaboration memory. There is no approval workflow for creation — visibility is the point.
- **Living documents**: Collaboration memories are expected to be updated frequently as work progresses. They are working artifacts, not archival records.
- **Participant-managed**: Edits require participant consensus. Any participant can update status, outcomes, and details.
- **Auto-expiry for suggestions**: Agent-suggested connections auto-expire if not acted upon. This prevents suggestion fatigue and keeps the system current.

---

## Agent-Suggested Connections

This is the most distinctive capability of the Collaboration component. Agents continuously monitor active Collaboration memories and detect opportunities for coordination through four mechanisms:

1. **Overlap detection**: Agents cluster active work-in-progress memories by domain, skills, and referenced data products. When multiple teams are working on similar problems independently, the agent creates a suggestion.
2. **Semantic similarity**: Agents compare the desired outcomes of active collaborations using vector similarity. High-similarity pairs trigger a suggestion.
3. **Skill matching**: When a Collaboration request specifies needed skills, agents scan skill advertisements for matches and suggest connections.
4. **Data product convergence**: When multiple teams reference the same Activity data products, agents flag the convergence as a potential coordination opportunity.

All agent suggestions require human acceptance. The agent creates the suggestion with a similarity score, a recommended action, and links to the relevant work items. Humans decide whether to accept (converting the suggestion into an active collaboration), reject (with a reason that helps the agent learn), or ignore (auto-expires).

---

## Governance

Collaboration has the lowest governance bar of all four components. This is deliberate — the value of Collaboration comes from visibility and low friction. If it is too hard to advertise what you are working on, people will not do it.

| Aspect | Detail |
|--------|--------|
| **Creation** | Any employee, any agent. No approval required |
| **Editing** | Any participant can update. Participant consensus for structural changes |
| **Visibility** | Default is division-wide. Creator can set narrower or broader |
| **Agent suggestions** | Created automatically, flagged for human review, auto-expire if not acted upon |
| **Review cadence** | Monthly for active collaborations. Stale collaborations surfaced by Memory Curation Agent |
| **Authority in conflicts** | Collaboration does NOT participate in the override hierarchy. It informs and connects but does not override Intent or Process |

---

## What Is Not in Collaboration

Three categories that were previously part of Collaboration have been relocated to where their governance profiles naturally belong:

| Former category | New home | Rationale |
|---|---|---|
| **External Relationship Memory** | Inter-Enterprise Memory Protocol (platform overview) | Requires Process-level authority, attestation, security classification inheritance — incompatible with Collaboration's low-friction model |
| **Partnership Record** | Inter-Enterprise Memory Protocol (platform overview) | Bilateral agreement records that govern cross-enterprise memories; already fully specified in the protocol |
| **Intent Cascade Working Group** | Active Curation (platform overview) | Structured governance mechanism with defined mandate, participants, and closure conditions — nothing organic about it |
