# Future: Boundary Scoping Dimension

> Full design: [archive/original/1. platform-overview.md](../../archive/original/1.%20platform-overview.md) -- Section 4, Boundary Dimension
> MVP scoping: [implementation/scoping/mvp-scoping.md](../scoping/mvp-scoping.md)

---

## When This Is Needed

The MVP scoping model covers four dimensions: organizational, domain, temporal, and data product. These are sufficient when memories are consumed within a single enterprise by agents with uniform access patterns.

The boundary dimension becomes necessary when:

- Memories need to be classified by the role of the relationship they sit within -- a finance memory and a sales memory are not equivalent in who should see them or what agents should act on them
- Inter-enterprise sharing requires protocol enforcement based on relationship type (customer, partner, supplier, regulator)
- Agent access control needs to vary by functional segment -- commercial agents should not consume corporate memories, and vice versa

The trigger is when agent deployments begin to span functional boundaries or when inter-enterprise memory sharing moves beyond manual, ad-hoc exchanges.

---

## Two Orientations

The boundary dimension has two orientations: internal and external. Internal boundaries reflect meaningful segmentation within the enterprise. External boundaries capture the enterprise's relationship with entities outside its boundary.

---

## Internal Boundary Roles

Internal boundary roles reflect organizationally real segments that carry security implications.

| Role | Functional Scope | Default Security Floor |
|------|-----------------|----------------------|
| `enterprise-wide` | Crosses all internal segments -- applicable everywhere | Low -- intentionally broad |
| `commercial` | Revenue-generating functions: Sales, Marketing, Customer Success, Go-to-Market | Standard |
| `delivery` | Execution functions: Professional Services, Engineering, Support | Standard |
| `operations` | Operational functions: IT, Supply Chain, Procurement | Standard |
| `corporate` | Governance functions: Finance, Legal, HR, Compliance, Risk | Elevated |
| `executive` | Leadership and strategic functions | High |
| `cross-function` | Explicitly spans multiple internal segments | Elevated -- reflects that the memory crosses an internal boundary |

---

## External Boundary Roles

External boundary roles capture the enterprise's relationship with an entity outside its boundary. The role determines which cross-org protocols apply.

| Role | Relationship | Protocols Applied |
|------|-------------|-------------------|
| `customer` | External entity buys from the enterprise | Entity tagging, right-to-forget, security classification inheritance |
| `partner` | Peer collaborative relationship | Inter-enterprise protocol, bilateral attestation, partnership lifecycle |
| `supplier` | External entity sells to the enterprise | Entity tagging, commitment memory, security classification inheritance |
| `regulator` | External entity has oversight authority | High default classification; memories typically sit in Intent or Process |

---

## Security Classification Floor

The boundary role sets a minimum classification level for a memory, independent of what is inherited from source data products. The effective classification is the maximum of the boundary floor and the inherited classification:

```
effective_classification = max(boundary_floor, inherited_classification)
```

This means a `corporate` memory derived from a low-classification data product is still classified at the corporate floor. The boundary role prevents under-classification. A memory tagged `executive` will always carry at least a High classification, regardless of what data product it originated from.

---

## Boundary and Agent Authority

Agents operating within a specific boundary role should only consume memories at or below that boundary level. Boundary scoping is enforced at read time alongside access control.

- A `commercial` agent has no standing to consume `corporate` memories
- A `delivery` agent working a customer engagement consumes `customer`-boundary memories for that entity -- not `partner` or `supplier` boundary memories
- An `enterprise-wide` agent can consume memories across all internal boundaries, but this is gated by the agent's security clearance matching the classification floor of each boundary

This means boundary enforcement operates as a second access gate layered on top of security classification. An agent must satisfy both: its security clearance must meet the memory's classification, and its boundary role must be compatible with the memory's boundary tag.

---

## Dependencies

| Dependency | Status | Why Needed |
|-----------|--------|------------|
| Security classification model | Required | Boundary floors are expressed in terms of classification levels |
| Inter-enterprise protocol | Required for external boundaries | External boundary roles trigger protocol enforcement for cross-org memory sharing |
