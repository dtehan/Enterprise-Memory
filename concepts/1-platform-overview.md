# Teradata Autonomous Knowledge Platform

## 1. Executive Summary

Enterprises generate vast institutional knowledge that lives fragmented across systems, people, and undocumented practice. Customer preferences sit in CRM notes. Process workarounds live in someone's head. Strategic intent is buried in board decks no one revisits. Teams working on overlapping problems never discover each other. When a decision needs to be made — by a human or an AI agent — the right context is scattered, stale, or simply missing.

The Teradata Autonomous Knowledge Platform organizes institutional knowledge into four distinct components, each serving a different purpose:

| Component | Core Question |
|-----------|---------------|
| **Intent** | *Who are we and what do we stand for?* |
| **Process** | *How do we operate and how is that evolving?* |
| **Activity** | *What is happening across our data products?* |
| **Collaboration** | *Who is working on what, and where should connections form?* |

Three of these form a **vertical cascade**: Intent shapes Process, which is reflected in Activity. Together they provide the structured context that humans need to make good decisions today, and that autonomous agents will need to act on the enterprise's behalf tomorrow — a **judgment stack** for decision-making.

The fourth component — **Collaboration** — operates alongside the cascade as a parallel, organic layer. It captures how people, teams, and agents coordinate across the organization outside of strict process boundaries.

Beneath the four components sits a **performance tier** — Working Memory — that enables agents to operate in real time. It is infrastructure, not a fifth component.

The agents that move knowledge between tiers and surface patterns across components are defined in the agent taxonomy. Agents are first-class entities with their own data products — capturing execution history, learned strategies, performance profiles, and lifecycle.

---

## 2. The Four-Component Model

```
    VERTICAL CASCADE                          PARALLEL LAYER
    (governance flow)                         (organic evolution)

+---------------------------+         +---------------------------+
|         INTENT            |<------->|      COLLABORATION        |
|  Identity | Values |      |         |                           |
|  Objectives | Tradeoffs   |         |  Work-in-progress         |
|  Red lines                |         |  Skills | Advertisements  |
|  "Who we are"             |         |  Agent-suggested          |
+-------------+-------------+         |  connections              |
              |                       |                           |
              | shapes / constrains   |  "Who is working on what" |
              v                       |                           |
+---------------------------+         |                           |
|         PROCESS           |<------->|   connects across all     |
|  Prescriptive + Descriptive|        |   cascade components      |
|  Gap tracking             |         |                           |
|  Exception catalog        |         |                           |
|  "How we operate"         |         |                           |
+-------------+-------------+         |                           |
              |                       |                           |
              | reflected in          |                           |
              v                       |                           |
+---------------------------+         |                           |
|         ACTIVITY          |<------->|                           |
|  AI-Native Data Products  |         +---------------------------+
|  Six-module architecture  |
|  "What is happening"      |
+-------------+-------------+
              |
              | consolidation
              v
+---------------------------+
|      WORKING MEMORY       |
|  Performance tier         |
|  Task-scoped | Ephemeral  |
|  "What agents hold now"   |
+---------------------------+
```

The components interact through three distinct flows:

- **Top-down cascade**: Intent shapes Process design, which shapes how Activity data products are built and governed. This is the primary alignment mechanism.
- **Bottom-up feedback**: Patterns observed in Activity surface Process gaps, which can challenge or inform strategic Intent. This keeps the platform grounded in operational reality.
- **Lateral collaboration**: Collaboration creates connections across all three cascade components. People working on Intent-driven initiatives discover people working on related Activity data products. Teams addressing Process gaps find others tackling similar challenges. Agents detect overlap and suggest coordination.

---

## 3. Component Summaries

### Intent

The enterprise's identity, values, strategic objectives, tradeoff logic, and non-negotiable boundaries. This is the "why" behind everything the organization does. Changes are deliberate, top-down, and versioned — old intents are archived, never deleted. Modification requires explicit executive authority.

Full detail: [Intent](2-intent.md)

### Process

How the enterprise operates — both as intended (prescriptive) and as it actually happens (descriptive). The gap between the two is explicitly tracked and is the primary feedback signal. Actively curated by process owners, with historical versions retained to show evolution.

Full detail: [Process](3-process.md)

### Activity

The data foundation layer, backed by AI-Native Data Products. Activity is where the enterprise's operational reality lives — not as distilled insights, but as self-describing, agent-discoverable data products with six integrated modules: Domain, Semantic, Search, Prediction, Observability, and Memory.

Full detail: [Activity](4-activity.md)

### Collaboration

The platform's internal visibility and connection layer. Collaboration makes work discoverable — so that people, teams, and agents working on related problems find each other before duplicating effort, and capabilities and expertise are visible to anyone who needs them. Low friction creation, frequently updated, archived on completion.

Full detail: [Collaboration](5-collaboration.md)

---

## 4. Cross-Component Dynamics

### Top-Down Cascade

When strategic intent changes, it cascades downward through Process to Activity:

```
          +---------+
          | INTENT  |----> Strategy change: "Prioritize self-service"
          +---------+
               |
               | Override: Process definitions must add self-service paths
               v
          +---------+
          | PROCESS |----> Process updated: Support now routes to KB first
          +---------+
               |
               | Guidance: Activity data products updated to reflect new process
               v
          +---------+
          |ACTIVITY |----> Data products capture self-service interactions
          +---------+
```

### Bottom-Up Feedback

When ground-level data reveals divergence from established process or intent:

```
Activity (Observability detects drift)
  --> Process gap flagged (prescriptive vs actual)
  --> [If systemic] Intent review triggered
```

1. Activity data product Observability modules detect operational drift — outcomes diverging from expectations, quality metrics trending downward, or new patterns emerging.
2. Pattern detection agents identify systematic drift and create Process gap records with supporting evidence from Activity.
3. If enough gaps accumulate or a gap is severe enough, it signals a need to revisit the Process definition — or even the Intent that drove it.

### Lateral Collaboration

```
          +---------+                    +---------------+
          | INTENT  |<--- aligns to ---->| COLLABORATION |
          +---------+                    +-------+-------+
               |                                 |
          +---------+                             |
          | PROCESS |<--- informs/requests -------+
          +---------+                             |
               |                                 |
          +---------+                             |
          |ACTIVITY |<--- discovers/uses ---------+
          +---------+
```

A team creates a work-in-progress Collaboration memory describing their initiative, linking it to relevant Intent and Activity. Agents scan active Collaboration memories and detect that another team is working on a related problem. If the connection is accepted, the teams coordinate — potentially discovering a Process gap that neither would have found alone, or building a shared solution that benefits both.

### Key Principles

- **The vertical cascade is the primary alignment mechanism.** Intent shapes Process, which is reflected in Activity. This is how the enterprise stays coherent.
- **Bottom-up feedback keeps the system honest.** Activity data reveals where the model meets reality. Process gaps are valuable data, not failures.
- **Collaboration enables organic evolution.** Not everything can or should flow through formal processes. Collaboration captures the human connections and emergent initiatives that drive innovation.
- **Exceptions at any level can signal a need to revisit higher components.** If Activity keeps generating exceptions to a Process, the process may need to change. If Process gaps consistently strain against an Intent, the intent may need re-examination.

### Feedback Loop

```
Activity patterns --accumulate--> Process gap detected --if systemic--> Intent review triggered
       ^                                  |                                    |
       |                                  v                                    v
       +------ updated guidance <-- process revised <---------- intent clarified or revised

                    Collaboration
                    connects people
                    and teams across
                    all three steps
```

---

## 5. Scoping Model

Memories don't live in a single hierarchy. They exist across multiple dimensions simultaneously.

```
Scoping Dimensions:
+-- Organizational:  Enterprise > Business Unit > Team
+-- Collaborative:   Cross-functional groups, project teams, partnerships
+-- Domain:          Sales, Support, Finance, Engineering, ...
+-- Temporal:        Active, Historical, Transitional
+-- Entity:          Customer, Partner, Supplier, Enterprise, Product, Market, Region
+-- Data Product:    dp:loyalty, dp:customer-360, dp:fraud-detection
+-- Boundary:        Internal roles (enterprise-wide, commercial, delivery,
                     operations, corporate, executive, cross-function)
                     External roles (customer, partner, supplier, regulator)
```

### How Scoping Works

A single memory can be tagged across multiple dimensions. For example:

> **Memory**: "Acme Corp's APAC procurement requires local entity invoicing"
> - **Organizational**: Enterprise-wide (affects any team dealing with Acme APAC)
> - **Domain**: Sales, Finance
> - **Entity**: Customer:Acme-Corp, Region:APAC
> - **Temporal**: Active (confirmed Q1 2026)

A Collaboration memory uses scoping differently:

> **Collaboration**: "APAC analytics team building churn prediction model"
> - **Collaborative**: collab:apac-churn-initiative
> - **Domain**: Customer-Analytics, Marketing
> - **Data Product**: dp:loyalty, dp:customer-360
> - **Organizational**: BU:APAC
> - **Temporal**: Active (started 2026-02-01, expected Q2 2026)

### Scoping Principles

- **Reference-based, not embedded.** Memories reference entities by pointer (`customer:acme-corp`), not by hardcoded name. When Acme Corp rebrands to Acme Global, the reference updates in one place, not in every memory.
- **Scopes change over time.** Teams reorganize, projects end, business units merge. The scoping model handles these transitions gracefully — memories don't disappear when the org chart changes.
- **Multi-dimensional tagging enables discovery.** A support engineer working with Acme Corp in APAC should see memories relevant to that customer, that region, and the support domain — regardless of which team originally created the memory.
- **Data Product scoping connects Activity to everything.** When a memory references a data product, it becomes discoverable by anyone working with that data product — enabling agents to detect convergence.
- **Privacy and access control overlay scoping.** Not every memory is visible to everyone. Scope tags determine *relevance*; access control determines *visibility*.
- **Boundary scoping captures the role of the relationship.** A memory's boundary role determines which protocols apply, what default security posture is appropriate, and which agents are authorized to consume it.

---

## 6. Integration with Enterprise Systems

The platform does not replace existing enterprise software. It sits alongside source systems — providing Intent, Process, and Collaboration context on top of the operational data that lives in Activity data products.

```
Source Systems              Cascade            Parallel Layer       Consumers

+----------------+     +----------------+   +---------------+   +----------------+
| Strategy docs  |     |                |   |               |   |                |
| Board minutes  |---->|    INTENT      |<->| COLLABORATION |   | Agent:         |
| Policy docs    |     |                |   |               |   | Judgment stack |
+----------------+     +-------+--------+   | Work-in-      |   | for autonomous |
                               |            | progress,     |-->| decisions      |
+----------------+     +-------v--------+   | skills,       |   |                |
| Process mining |     |                |   | agent-        |   | Human:         |
| BPM tools      |---->|    PROCESS     |<->| suggested     |   | Search,        |
| Runbooks/SOPs  |     |                |   | connections   |   | dashboards,    |
+----------------+     +-------+--------+   |               |   | contextual     |
                               |            | "Who is       |   | prompts        |
+----------------+     +-------v--------+   |  working on   |   |                |
| CRM, ERP       |     |                |   |  what"        |   +----------------+
| ITSM, IoT      |---->|    ACTIVITY    |<->|               |
| Transactions   |     | (AI-Native DPs)|   |               |
+----------------+     +----------------+   +---------------+
```

### Integration Principles

- **Intent and Process memories are distilled knowledge, not copies of source data.** A strategy document contains hundreds of pages. The corresponding Intent memory is a distilled statement. The memory links back to the source document as evidence, but it is not a duplicate.
- **Activity IS the operational data, structured as data products.** Unlike Intent and Process, Activity does not distill — it captures operational reality directly through the six-module AI-Native Data Product architecture.
- **Collaboration is extracted from communication and coordination tools.** Agents monitor Slack channels, Jira boards, and other coordination platforms to identify collaboration signals — teams forming, skills being sought, work overlapping.
- **Bidirectional linking.** Memories point to source records (evidence links). Source systems can surface relevant memories in context.
- **Source system changes can trigger memory review.** When a CRM account status changes or a process mining tool detects a significant shift, related memories are flagged for review.

---

## 7. Trust and Governance Principles

The value of the platform depends entirely on trust. If people or agents can't trust the memories, they won't use them.

### Authority Hierarchy

The vertical cascade establishes a clear authority hierarchy: **Intent overrides Process, which overrides Activity.** Collaboration does not participate in the override hierarchy — it informs and connects but does not carry governance authority over the other components.

### No-Deletion Principle

No agent, in any class, deletes a memory. What the platform calls "deletion" — including compliance-mandated erasure — is always a retirement: the memory is no longer surfaced to agents, but the fact that it existed and was deliberately retired is preserved. This is a governance principle, not a technical limitation. The audit trail is immutable by design — its integrity depends on the guarantee that nothing is silently removed.

### Audit Trail Principle

Every memory change — create, edit, override, archive, restore — is logged with who made the change, when, why, and what was changed. The audit trail is immutable. It cannot be edited or deleted. A memory without provenance is an assertion; a memory with provenance is knowledge.

### Conflict Resolution Precedence

When memories contradict each other, resolution follows a clear order:

1. **Component hierarchy**: Intent overrides Process, which overrides Activity.
2. **Authority level**: Within a component, memories from higher-authority sources take precedence.
3. **Recency**: When authority is equal, more recently reinforced memories take precedence.
4. **Specificity**: A memory scoped to a specific customer overrides a general memory when dealing with that customer.

Unresolved conflicts are flagged for human review.

### Governance Overhead Principle

Governance overhead that kills the system is worse than no governance at all. The platform inverts the default: **automation handles routine governance; human review is reserved for high-consequence decisions.** Routine memory creation, reinforcement, gap detection, and curation execute automatically with full audit trails. Monitoring and anomaly detection provide the safety net. Humans focus on strategic decisions — Intent changes, quarantine authorization, cross-domain alignment — where the blast radius justifies the cost of human review.

---

## 8. From Human to Agent Consumption

### Phase 1: Human Consumption

Memories are surfaced through:
- **Search**: "What do we know about Acme Corp's procurement process?"
- **Dashboards**: Process health views showing gaps, Collaboration activity showing who is working on what.
- **Contextual prompts**: When a support agent opens a ticket, relevant memories appear. When starting a new initiative, active Collaborations in the same domain are surfaced.

Collaboration is introduced in Phase 1 because it is inherently human-oriented — people advertising their work, discovering partners, and building connections.

### Phase 2: Agent-Assisted

AI helps curate, surface, and connect memories. Humans remain in the loop.
- AI identifies potential Process gaps by comparing Activity patterns against prescriptive definitions.
- AI surfaces relevant memories proactively during workflows.
- AI monitors Collaboration memories and suggests connections between teams.
- Humans approve, correct, or reject AI suggestions.

Activity data products are integrated in Phase 2, establishing the data foundation that enables richer gap detection and pattern recognition.

### Phase 3: Agent-Autonomous

Agents consume all four components as their operating context:

| Component | Agent Use |
|-----------|-----------|
| **Intent** | Provides the agent's value system. Tells it what the enterprise cares about, what tradeoffs to make, and what lines never to cross. |
| **Process** | Provides the agent's operating procedures. Tells it how to handle standard situations, what exceptions exist, and where the known gaps are. |
| **Collaboration** | Provides discovery of relevant teams, skills, and ongoing work. Agents suggest connections, coordinate across initiatives, and accelerate problem-solving. |
| **Activity** | Provides the operational data foundation. Agents consume data products directly via their Semantic and Search modules for autonomous discovery and querying. |

An agent making a customer support decision would:
1. Check **Intent**: Are there any red lines or values relevant to this situation?
2. Check **Process**: What does the prescribed process say? Are there known exceptions for this customer?
3. Check **Collaboration**: Is anyone else working on a related issue with this customer?
4. Check **Activity**: Query the customer data product directly — what is the current state of the relationship, recent transactions, predicted churn risk?

---

## 9. Future Direction — Memory as Cognition

The platform as designed treats enterprise memory as **infrastructure** — a structured store that agents consult to make better decisions. This is the right foundation for the near and medium term.

The longer-term direction — not a current workstream, but the horizon the platform is building toward — is **memory as cognition**: memory that is constitutive of how agents think, not just what they retrieve.

The distinction:

- **Infrastructure memory** (this platform today): agents retrieve Intent, check Process, query Activity. Memory is consulted.
- **Cognitive memory** (future direction): accumulated Intent memories shape what an agent perceives as relevant. Internalized Process patterns shape what options an agent generates. Confirmed behavioral guidance shapes how the agent acts before it retrieves anything. Memory is constitutive.

This is a long-horizon capability. It requires:
- The platform's memory stores to mature and accumulate sufficient depth
- The ontology foundation to advance toward a shared enterprise vocabulary
- Research and design work on how institutional memory shapes agent priors at instantiation

The questions this work will eventually address:
- How do memories become priors rather than lookups?
- How does an agent develop institutional judgment — knowing *why* the rules exist, not just what they are?
- What is the difference between an agent that knows the enterprise's values and one whose reasoning is shaped by them?

These questions sit at the frontier of AI architecture research. This platform is designed so that when the answers become actionable, the memory infrastructure is already in place to support them.
