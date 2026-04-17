# Design Principles

> *The ideas that make this framework distinctive.*

These principles cut across every component of the platform. They are not implementation details -- they are the foundational decisions that shape how the system behaves and why.

---

**1. No Deletion, Only Retirement**

Memories are versioned and archived, never deleted. The audit trail is immutable. Right-to-be-forgotten is implemented through retirement, not erasure -- the memory is removed from active queries but its existence and lineage are preserved in the audit record. This matters because institutional knowledge includes knowing what was known and when. Deleting a memory destroys the ability to understand past decisions in their original context.

*Applies to:* All memory components. Agent data products. Process gap records. The Memory Modification Agent implements this through full-diff audit trails.

---

**2. Valence is First-Class**

Every process-associated memory carries positive, negative, or neutral valence. Agents receive the full picture -- including what is known not to work. Without this, institutional knowledge has a survivorship bias problem: only successful patterns get recorded, and agents walk into known failure modes because nobody captured the warning. Negative valence memories are as valuable as positive ones.

*Applies to:* Process memories, Activity data product Memory modules, agent Memory modules. Execution agents consume valence at task start alongside Intent and Process snapshots.

---

**3. The Gap is Data, Not Failure**

The divergence between prescriptive process (how it should work) and actual practice (how it does work) is the primary feedback signal in the platform. Gaps reveal where reality has outgrown intention. Some gaps need fixing -- actual practice has drifted in harmful ways. Others need formalizing -- actual practice has evolved in beneficial ways that the prescribed process has not yet captured. Treating all gaps as failures kills the feedback loop.

*Applies to:* Alignment agents (the primary producers of gap records), Process component, the escalation pathway from Process to Intent.

---

**4. Agents Cannot Write Above Their Authority**

Execution agents write to working memory only. Consolidation agents write to Activity only. Alignment agents write to Process gap records only. Escalation writes review requests, never Intent directly. Pattern surfacing writes candidates, never confirmed memories. Each class has a strict write ceiling. This prevents noise from polluting high-tier knowledge and ensures that the volume of execution-level activity does not overwhelm the slower, more deliberate layers of institutional memory.

*Applies to:* All agent classes. Enforced at write time by the platform, not by agent self-policing.

---

**5. The Intersection Rule**

A sub-agent's effective write authority is the intersection of its own registered authority and its orchestrator's authority. Never additive. An orchestrator cannot grant authority it does not itself hold, and a sub-agent cannot exercise authority beyond what its orchestrator was permitted to initiate. This prevents authority escalation through agent spawning -- without it, an agent could write to any domain simply by spawning a sub-agent with broader scope.

*Applies to:* All agent hierarchies. The hierarchical provenance model in the agent taxonomy. Enforced at write time.

---

**6. Override Hierarchy**

Intent overrides Process, which overrides Activity. When memories conflict, the hierarchy resolves them -- a Process memory that contradicts an Intent memory is the one that must change, not the other way around. Collaboration is explicitly excluded from the override chain. It informs and connects but does not constrain. This gives the platform a clear resolution path for contradictions without requiring case-by-case adjudication.

*Applies to:* The vertical cascade (Intent, Process, Activity). Memory conflict resolution. The Memory Curation Agent's Intent cascade workflow.

---

**7. Evidence Links Keep Memories Grounded**

A memory without evidence is an assertion; a memory with evidence is knowledge. Every agent-generated memory must include pointers to source systems, events, or observations that support it. Evidence links make memories auditable, challengeable, and traceable. They also enable confidence scoring -- a memory supported by diverse, independent evidence sources is qualitatively stronger than one supported by a single observation.

*Applies to:* All agent-written memories across Activity, Process gap records, and agent Memory modules. The reinforcement model uses evidence diversity as a confidence multiplier.

---

**8. Agent Data Products are Separate from Domain Data Products**

Domain data products capture business reality (outside-in) -- what customers do, what transactions occur, what the business looks like. Agent data products capture agentic reality (inside-out) -- what agents have done, learned, and become. They share implementation patterns but serve fundamentally different purposes. Domain products are owned by domain teams and decay without source feeds. Agent products are owned by agent-building teams and grow richer with use. Conflating the two creates confused ownership and governance.

*Applies to:* The Activity component (domain data products) and the agent data product architecture. Trust calibration queries agent data products, not domain ones.

---

**9. Human Validation Gates High-Consequence Decisions**

Agents surface signals; humans make decisions at the Intent and Process levels. Pattern surfacing agents write candidates, not confirmed memories. Escalation agents write review requests, not Intent changes. The Memory Integrity Agent writes alerts, not quarantine actions. The automation model handles routine governance -- consolidation, gap records, strength updates -- while human review is reserved for strategic, security, or cross-domain decisions.

*Applies to:* Escalation agents, pattern surfacing agents, the Memory Integrity Agent, dispute resolution, Intent changes.

---

**10. Memories Strengthen Through Reinforcement**

A memory observed once is qualitatively different from one observed 30 times across independent contexts. Reinforcement count and source diversity drive confidence, not just time or authority. When a consolidation agent encounters a pattern that already exists, it reinforces rather than duplicates. This means that frequently confirmed, independently observed knowledge rises in confidence naturally, while one-off observations remain appropriately tentative.

*Applies to:* Activity data product Memory modules, agent Memory modules, the confidence and decay model, consolidation agent behavior.

---

**11. Governance Must Not Kill the System**

Universal human review is unsustainable at scale. The default should be automation with monitoring; human review should be reserved for high-consequence decisions. A review queue that grows faster than it is cleared causes the platform to atrophy -- memories pile up as candidates, insights go stale, and agents operate on increasingly outdated knowledge. The governance automation model defines tiers: automated with audit trail, automated with monitoring, and human-required -- with the Memory Integrity Agent as the safety net for the automated tiers.

*Applies to:* The governance automation model across all components. Pattern surfacing validation flow. Memory Curation Agent sweep cadence.

---

**12. Collaboration is Parallel, Not Hierarchical**

Collaboration operates alongside the vertical cascade (Intent, Process, Activity), not within it. It has the lowest governance bar because its value comes from visibility, and visibility requires low barriers. Collaboration makes work discoverable, surfaces capabilities, and enables agents to detect coordination opportunities -- but it does not participate in the override hierarchy. It informs; it does not constrain. External relationships and partnership records are governed separately by the inter-enterprise protocol, not by Collaboration.

*Applies to:* The Collaboration component, the Collaboration Detection Agent, work-in-progress signals, skill advertisements, shared context artifacts.
