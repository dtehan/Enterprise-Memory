# Implementation Roadmap

This directory contains the implementation specifications for the Teradata Autonomous Knowledge Platform. Each subdirectory covers a specific capability area, with MVP docs defining what to build first and future docs defining what to add later.

For the conceptual architecture behind these specs, see [concepts/](../concepts/).

---

## Phasing Overview

### MVP — Get the Platform Running

The MVP delivers a functional memory platform with human governance, three agent classes, and a simple strength model. It is sufficient to demonstrate the vertical cascade (Intent → Process → Activity), Collaboration as a parallel layer, and working memory consolidation.

| Area | MVP Scope | Doc |
|------|-----------|-----|
| **Memory Schema** | ~13 core fields per memory record | [mvp-memory-record.md](memory-schema/mvp-memory-record.md) |
| **Agent Classes** | Execution, Consolidation, Alignment (with escalation mode) | [mvp-agent-classes.md](agent-architecture/mvp-agent-classes.md) |
| **Agent Registry** | 8 fields for authority enforcement | [mvp-agent-registry.md](agent-architecture/mvp-agent-registry.md) |
| **Agent Data Products** | Identity + Observability + Memory + Eval Results | [mvp-agent-data-product.md](agent-data-products/mvp-agent-data-product.md) |
| **Governance** | Human reviews everything above Activity | [mvp-governance.md](governance/mvp-governance.md) |
| **Memory Strength** | Reinforcement count + diversity flag + TTL | [mvp-strength-model.md](memory-strength/mvp-strength-model.md) |
| **Security** | Authority enforcement + basic pre-write validation | [mvp-security.md](security/mvp-security.md) |
| **Entity Tagging** | Typed entity refs + basic right-to-forget | [mvp-entity-tagging.md](entity-memory/mvp-entity-tagging.md) |
| **Scoping** | 4 dimensions: org, domain, temporal, data product | [mvp-scoping.md](scoping/mvp-scoping.md) |

### Future — Add When Triggered

Each future capability has a **trigger condition** — the operational reality that makes it necessary. Don't build these until the trigger fires.

| Area | Capability | Trigger | Doc |
|------|-----------|---------|-----|
| **Memory Schema** | Entity origin, security classification, cross-enterprise fields, ontology | Right-to-forget nuance, multi-tenant access, federation, cross-domain reasoning | [future-extensions.md](memory-schema/future-extensions.md) |
| **Agent Architecture** | Escalation as dedicated class | Cross-domain gap accumulation outgrows alignment agents | [future-escalation-pattern.md](agent-architecture/future-escalation-pattern.md) |
| **Agent Architecture** | Pattern surfacing (tacit, cultural, negative) | Enough Activity data for emergent pattern detection | [future-pattern-surfacing.md](agent-architecture/future-pattern-surfacing.md) |
| **Agent Architecture** | Governance agents (Integrity, Curation, Modification) | Automated governance tiers enabled | [future-governance-agents.md](agent-architecture/future-governance-agents.md) |
| **Agent Data Products** | Memory: numeric confidence and decay | Memory volume outgrows count + flag + TTL model | [future-memory.md](agent-data-products/future-memory.md) |
| **Agent Data Products** | Performance Profile + trust calibration | Cross-agent trust weighting needed | [future-performance-profile.md](agent-data-products/future-performance-profile.md) |
| **Agent Data Products** | Full Eval Store (suites, cases, deployment gating) | Eval infrastructure matures beyond pass/fail | [future-eval-store.md](agent-data-products/future-eval-store.md) |
| **Agent Data Products** | User-context graph (role-keyed) | Uniform retrieval too slow or noisy at scale | [future-user-context-graph.md](agent-data-products/future-user-context-graph.md) |
| **Agent Architecture** | Retrieval specialist + graph builder | Co-dependent with user-context graph | [future-retrieval.md](agent-architecture/future-retrieval.md) |
| **Governance** | Three-tier automation model | Human review volume exceeds capacity | [future-automation-tiers.md](governance/future-automation-tiers.md) |
| **Governance** | Graceful degradation | Tier 3 queue backs up during org change | [future-graceful-degradation.md](governance/future-graceful-degradation.md) |
| **Memory Strength** | Numeric confidence, decay curves, clustering | Memory volume justifies the math | [future-confidence-model.md](memory-strength/future-confidence-model.md) |
| **Security** | Adversarial resilience (threat model, monitoring, quarantine) | Automated governance active, agent volume high | [future-adversarial-resilience.md](security/future-adversarial-resilience.md) |
| **Security** | Inter-enterprise memory protocol | Bilateral enterprise partnerships | [future-inter-enterprise.md](security/future-inter-enterprise.md) |
| **Entity Memory** | Population promotion + full right-to-forget | Privacy nuance beyond retire-the-whole-memory | [future-population-promotion.md](entity-memory/future-population-promotion.md) |
| **Scoping** | Boundary dimension (internal/external roles) | Inter-enterprise sharing, role-based access control | [future-boundary-dimension.md](scoping/future-boundary-dimension.md) |

### Suggested Build Order

1. **MVP** — all MVP docs, deployed together
2. **Numeric confidence model** — replaces categorical confidence, enables decay
3. **Pattern surfacing agents** — adds tacit/cultural/negative knowledge detection
4. **Governance automation tiers** — shifts routine governance to automation
5. **Governance agents** (Integrity, Curation, Modification) — safety net for automated governance
6. **Escalation as dedicated class** — when cross-domain gap patterns warrant it
7. **Advanced agent data products** (Memory numeric confidence/decay, Performance Profile, full Eval Store)
8. **User-context graph + retrieval specialist** — when uniform retrieval no longer scales; built together
9. **Entity origin and population promotion** — when right-to-forget needs nuance
10. **Security classification and boundary scoping** — when multi-tenant access control is needed
11. **Inter-enterprise protocol** — when bilateral partnerships require shared memory
12. **Adversarial resilience** — when agent volume and automation make behavioral monitoring critical
13. **Graceful degradation** — when governance queue health becomes an operational concern
