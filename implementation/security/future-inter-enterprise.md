# Future: Inter-Enterprise Memory Protocol

When agents from two enterprises interact at the boundary -- a supplier commitment, a negotiated agreement, an SLA breach resolution -- both sides need memory of what happened. The inter-enterprise memory protocol provides a mechanism for linking those memories without requiring either party to give the other write access to their systems.

---

## When Needed

The protocol is needed when two enterprises need shared memory of boundary events:

- Supplier commitments (delivery dates, pricing agreements, volume commitments)
- SLA breaches and their resolutions
- Negotiated agreements and their terms
- Joint incident investigations and outcomes
- Partnership milestones and governance decisions

Without this protocol, each enterprise maintains its own unlinked memory of boundary events. Discrepancies between the two records go undetected until they surface as operational disputes.

---

## Reference and Attestation Model

Memory content stays inside each enterprise. What crosses the boundary is a lightweight reference -- enough for the other party to create their own corresponding memory and link it.

A memory can only participate in this protocol if its `security_classification` explicitly permits external sharing. The classification is the gate; the protocol operates within it.

### Reference Format

When Enterprise A creates a memory of a boundary event and invites Enterprise B to link:

| Reference Field | Description | Example |
|---|---|---|
| `memory_ref_id` | Unique identifier for this reference | `ref:teradata-acme-20260410-001` |
| `originating_enterprise` | Enterprise A's identifier | `enterprise:teradata` |
| `event_type` | Class of boundary event | `commitment` \| `agreement` \| `incident` \| `escalation` \| `resolution` |
| `event_date` | When the boundary event occurred | `2026-04-10` |
| `invitation_expires` | When the invitation to link lapses | `2026-05-10` |

The reference contains no memory content. Enterprise B creates their own memory of the event independently, then links it using the reference ID.

---

## Attestation States

Attestation tracks whether both parties agree on the existence and substance of a boundary event.

```
Enterprise A creates memory, shares reference  -->  pending_counterpart
  |  Enterprise B creates and links their memory
Both parties attest to their own memory         -->  agreed
  |  either party updates their memory
                                                -->  pending_counterpart  (resets -- other party must re-attest)
  |  Enterprise B flags material difference between the two records
                                                -->  disputed  (surfaces for human review on both sides)
  |  invitation expires with no response
                                                -->  unlinked  (Enterprise A's memory stands; no counterpart record exists)
```

`unlinked` is a meaningful state -- it records that a boundary event was logged by one party and the other did not acknowledge it. This is itself institutional knowledge about the relationship.

### Resolution Outcomes

Dispute resolution produces one of two outcomes:

| Outcome | Meaning |
|---|---|
| `agreed` | Both parties updated their memories to reflect a mutually accepted version. Both re-attested. |
| `resolved_with_divergence` | Both parties' memories legitimately represent their own perspective on the event. Neither is retracted. Both are attested as "our view." The dispute is closed without a single convergent record. |

`resolved_with_divergence` acknowledges that two enterprises can have legitimately different institutional memories of the same event. Forcing convergence is not always possible or appropriate.

---

## Governance and Escalation

Cross-enterprise memories require **Process-level authority** for attestation -- a process owner or domain lead, not an open employee. This reflects the weight that boundary commitments carry.

When a dispute is raised, it escalates by one layer above the component level of the disputed memory:

| Disputed Memory Component | Dispute Escalates To |
|---|---|
| Activity | Process-level authority on both sides |
| Process | Intent-level authority (executive) on both sides |

The escalation is not automatic -- it surfaces the dispute to the appropriate human authority and convenes the dispute resolution agent team.

---

## Dispute Resolution Agent Team

Cross-enterprise disputes are not resolved by a single agent. A structured team of five is convened, each member bringing a different lens to the resolution:

| Agent Role | What It Contributes |
|---|---|
| **Intent-lens agent** | Checks proposed resolutions against organizational values and red lines. Asks: does this resolution align with who we are and what we have committed to? |
| **Process-lens agent** | Evaluates process implications. Asks: does this resolution require a process change, and does it create a precedent that conflicts with existing process? |
| **Activity-lens agent** | Grounds the dispute in operational data. Asks: what does the evidence in Activity data products show about the disputed event? |
| **Partnership-lens agent** | Examines the cross-enterprise relationship history. Asks: what has the pattern of this relationship been, and what has precedent looked like in prior disputes? |
| **Orchestrating agent** | Synthesizes the four perspectives, surfaces the key tensions, and presents a resolution proposal with supporting rationale to the appropriate human authority |

The human authority at the appropriate escalation level makes the final decision. The agent team does the analysis; humans resolve.

---

## External Relationship Memories

External relationship memories capture the accumulated context of working across an organizational boundary -- entity-specific or cohort-derived knowledge about customers, partners, and suppliers built up over repeated interactions.

These memories live under the inter-enterprise protocol because they require Process-level authority, attestation, and security classification inheritance -- a governance profile fundamentally different from the low-friction internal visibility that Collaboration provides.

**Examples:**
- "Acme Corp always requires local entity invoicing -- accumulated across 14 interactions over 18 months."
- "APAC procurement cycles for Tier 1 partners consistently run 3 weeks longer than prescriptive process assumes -- confirmed across 8 partners."

### Governance Profile

| Aspect | Detail |
|---|---|
| **Creation** | Process owner or domain lead. Reflects a boundary commitment. |
| **Editing** | Participant consensus with Process-level sign-off for substantive changes. |
| **Attestation** | Required from both parties for inter-enterprise memories. Governed by the attestation protocol above. |
| **Visibility** | Default is `external` for the relevant partner. Governed by security classification. |
| **Agent suggestions** | Created automatically; require Process-level human acceptance before becoming active. |
| **Review cadence** | Continuous for active external relationships. On partnership close for records. |

External relationship memories follow the entity memory model for origin tracking, population promotion, and right-to-forget semantics.

---

## Partnership Records and Lifecycle

Partnership records are bilateral agreement records that govern the relationship between two enterprises. Every cross-enterprise memory is linked to a `partnership_ref`.

- **While the partnership is active**: new cross-enterprise memories can be created and linked
- **When the partnership ends**: existing memories are preserved (historical record retained), the `partnership_ref` is marked closed, and no new memories can be created under it
- **Cross-reference links**: existing links remain intact -- they become historical references to a closed partnership, not broken links

### Lifecycle

```
Partnership created  -->  active
  |
  |  Normal operations: memories created, attested, disputed, resolved
  |
Partnership closed   -->  closed
  |
  |  Existing memories preserved
  |  No new memories created under this partnership_ref
  |  Cross-reference links remain intact as historical references
```

---

## Employee Memory -- Ownership, Portability, and Anonymous Contribution

### Ownership

The enterprise owns all memories generated through work on enterprise devices and systems. No opt-in model is required for knowledge extraction from work activity. Employment on enterprise systems is the implicit basis for institutional knowledge capture.

This covers:
- Collaboration memories created from communication tool monitoring (Slack, Teams, etc.)
- Behavioral patterns detected by pattern surfacing agents operating over Activity
- Provenance records attributing memories to employees as authors or validators
- Task contexts generated by execution agents acting on an employee's behalf

### Portability

On employee departure, memories remain with the enterprise. The departing employee does not have the right to remove memories they authored, validated, or contributed to, and does not carry memories with them.

The departing employee remains named in the provenance chain. This is an employment record -- not a personal data record subject to GDPR right-to-be-forgotten. The provenance reference is preserved exactly as employment contracts, project records, and code commits are preserved.

### Anonymous Contribution Pathway

Some institutional knowledge will only surface if employees can contribute without attribution. Process workarounds everyone uses but no one admits, failure modes that are politically sensitive, cultural norms that are uncomfortable to name directly -- these are real signals.

**How it works:**

Anonymous contributions are submitted through a dedicated channel that does not capture or record identity. The memory is created with `provenance: anonymous_contribution`. No author link is stored -- not in the memory, not in the audit trail.

**Decay mechanics:**

Anonymous memories decay significantly faster than attributed memories -- `decay_rate x 3.0` applied while memory's only provenance is `anonymous_contribution`.

| Reinforcement Band | Attributed Half-Life | Anonymous Half-Life |
|---|---|---|
| 1-5 | ~70 days | ~23 days |
| 6-20 | ~230 days | ~77 days |

Without corroboration arriving within approximately 90 days, an anonymous memory's `effective_confidence` falls below 0.1 and it becomes a stale candidate for retirement -- effectively self-retiring without a governance decision.

**Transition to attributed corroboration:**

When an attributed source independently reinforces an anonymous memory, the decay modifier is removed. Standard decay rates apply from that point forward. The anonymous origin is preserved in the evidence chain; subsequent reinforcement is attributed.

One rule is absolute: **anonymous signal alone cannot yield `confirmed` institutional knowledge.** At least one attributed human validation is required for a `pattern` to `confirmed` transition, regardless of how many anonymous reinforcements have accumulated.

**Rate limiting:**

Anonymous submissions are rate-limited per channel per 24-hour window (configurable). This closes the adversarial surface: high-volume anonymous submissions to a specific semantic area would otherwise be a low-friction version of the reinforcement flooding attack. The Memory Integrity Agent monitors anonymous submission rate as part of its behavioral monitoring and flags anomalous volumes for human review.

Submissions that arrive when the rate limit is reached are queued rather than discarded. They are processed in the next available window -- legitimate signal is preserved while flooding is prevented.

---

## Depends On

- **Security classification model** -- the classification is the primary gate for whether a memory can participate in the inter-enterprise protocol. Without classification, there is no mechanism to prevent sensitive memories from crossing the boundary.
- **Entity memory model** -- external relationship memories follow entity origin tracking, population promotion, and right-to-forget semantics. Without entity tagging, right-to-forget across enterprise boundaries is not resolvable.
- **Boundary scoping dimension** -- the boundary role (customer, partner, supplier, regulator) determines which protocols apply and which default security floor is appropriate. Without boundary scoping, there is no differentiation between internal and external memory governance.
