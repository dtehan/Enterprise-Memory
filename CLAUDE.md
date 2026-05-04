# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

This is a pure documentation repository containing the design specification for the **Teradata Autonomous Knowledge Platform** — an enterprise memory framework that organizes institutional knowledge for human and AI agent consumption. There are no build steps, tests, or deployable artifacts.

## Repository Structure

The repository separates **concepts** (the ideas) from **implementation** (how to build it):

```
concepts/           # What and why — stable, readable, not implementation-bound
implementation/     # How to build it — MVP vs future, with trigger conditions
archive/original/   # Original monolithic docs, preserved for reference
```

### Concepts (start here)

| File | Purpose |
|------|---------|
| `concepts/1-platform-overview.md` | The four components, vertical cascade, feedback loops, scoping, governance principles, phased adoption |
| `concepts/2-intent.md` | Strategic Identity: values, objectives, tradeoffs, red lines |
| `concepts/3-process.md` | Operational Design: prescriptive vs descriptive, gap tracking, tacit/cultural/negative knowledge |
| `concepts/4-activity.md` | Data Foundation: AI-Native Data Products and the six-module architecture |
| `concepts/5-collaboration.md` | Organic Evolution: work-in-progress, skill advertisements, agent-suggested connections |
| `concepts/6-working-memory.md` | Performance tier: in-flight agent state, three-tier architecture, consolidation |
| `concepts/7-agents.md` | 3 core agent classes + specialist roles, intersection rule, hierarchical provenance |
| `concepts/8-agent-data-products.md` | Why agent data is separate from domain data, module architecture |
| `concepts/9-design-principles.md` | 12 cross-cutting design principles |

### Implementation

Each subdirectory has `mvp-*.md` (build first) and `future-*.md` (build when triggered) docs:

| Directory | Covers |
|-----------|--------|
| `implementation/memory-schema/` | Memory record fields — MVP (~13 fields) and future extensions |
| `implementation/agent-architecture/` | Agent classes, registry, escalation, pattern surfacing, governance agents |
| `implementation/agent-data-products/` | Agent data product modules — MVP (3) and future (Memory, Performance Profile, full Eval Store) |
| `implementation/governance/` | Governance model — MVP (human reviews above Activity) and future (automation tiers, graceful degradation) |
| `implementation/memory-strength/` | Strength model — MVP (count + diversity flag + TTL) and future (numeric confidence, decay curves) |
| `implementation/security/` | Security — MVP (authority enforcement, basic validation) and future (adversarial resilience, inter-enterprise protocol) |
| `implementation/entity-memory/` | Entity tagging — MVP (typed refs, basic right-to-forget) and future (population promotion) |
| `implementation/scoping/` | Scoping dimensions — MVP (4 dimensions) and future (boundary dimension) |

See `implementation/README.md` for the full roadmap and suggested build order.

## Core Architecture

**Vertical Cascade** (governance flows top-down, feedback flows bottom-up):
- **Intent** → shapes → **Process** → reflected in → **Activity**
- Bottom-up: Activity Observability drift → Process gap records → Intent review requests

**Parallel Layer**: **Collaboration** — operates alongside the cascade, not within it. Makes work discoverable, surfaces capabilities, enables agents to detect coordination opportunities.

**Performance Tier**: **Working Memory** — ephemeral, task-scoped, below Activity. Consolidation agents promote task observations into Activity on task completion.

## Agent Architecture (MVP)

Three core agent classes with strict read/write authority boundaries:

- **Execution** — does work; writes to working memory only
- **Consolidation** — domain-specialist; promotes task context into Activity
- **Alignment** — compares Activity against Process; writes Process gap records (with escalation mode for Intent review requests)

Specialist roles (conceptual, built as needed): Escalation, Pattern Surfacing, Collaboration Detection, Memory Modification, Memory Curation, Memory Integrity, Dispute Resolution Team, Retrieval, User-Context Graph Builder.

Authority is governed by the **intersection rule**: a sub-agent's effective write authority is the intersection of its own registered authority and its orchestrator's authority — never additive.

## Key Design Principles

See `concepts/9-design-principles.md` for the full list. The core principles:

- **No deletion, only retirement**: Memories are versioned and archived, never deleted.
- **Valence is first-class**: Every process memory carries positive, negative, or neutral valence.
- **The gap is data, not failure**: Prescriptive vs descriptive divergence is the primary feedback signal.
- **Agents can't write above their authority**: Strict tier boundaries prevent noise from polluting high-tier knowledge.
- **Agent data products are separate from domain data products**: Outside-in (business reality) vs inside-out (agentic reality).
- **Governance must not kill the system**: Automation handles routine; human review is reserved for high-consequence decisions.
