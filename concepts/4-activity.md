# Activity — Data Foundation

> *What is happening across our data products?*

Activity is the data foundation layer, backed by AI-Native Data Products. It is where the enterprise's operational reality lives — not as distilled insights, but as self-describing, agent-discoverable data products with six integrated modules. Activity sits at the bottom of the vertical cascade — shaped by Intent through Process, and feeding observations back up.

---

## Relationship to AI-Native Data Products

Activity is not a separate data store within the Autonomous Knowledge Platform — it IS the collection of AI-Native Data Products deployed across the enterprise. The platform provides Intent, Process, and Collaboration context that data products lack on their own. Activity provides the operational reality that the other components need to stay grounded.

---

## The Six-Module Architecture

Every AI-Native Data Product implements six integrated modules:

| Module | Purpose | Relationship to the Platform |
|--------|---------|------------------------------|
| **Domain** | Core business entities with bi-temporal tracking | The operational data that Intent, Process, and Collaboration are ultimately about |
| **Semantic** | Machine-readable metadata and domain ontology enabling agent discovery and cross-domain reasoning | Enables agents to autonomously discover and navigate Activity data; also used by platform agents to find relevant data products for Collaboration suggestions |
| **Search** | Vector embeddings for similarity queries | Powers "find things like this" queries within Activity; also enables semantic similarity for Collaboration overlap detection |
| **Prediction** | Feature store and ML model outputs | Provides engineered features that Process gap detection can consume; supports data-driven decision-making |
| **Observability** | Event tracking, data quality metrics, agent outcomes | The primary feedback mechanism from Activity back to Process — replaces the old pattern of distilled insights bubbling up |
| **Memory** | Agent state, interaction logs, learned strategies | Captures what agents did, which tables they queried, and what worked — distinct from platform memories (Intent, Process, Collaboration) |

---

## How Activity Replaces Interaction

The previous framework included an "Interaction" layer that stored distilled insights and contextual snapshots from customer, project, support, and sales interactions. Activity takes a fundamentally different approach: instead of storing distilled conclusions as standalone memories, it captures operational data in self-describing data products that agents and humans can query directly.

| Former Interaction Category | Now Lives In | How It Works |
|----------------------------|-------------|--------------|
| **Customer insights** | Customer data product (Domain + Memory modules) | Customer preferences, communication style, and relationship history are captured as entity-level data in Domain and as agent-learned strategies in Memory |
| **Project learnings** | Project data product (Memory + Observability modules) | Lessons learned and estimation accuracy tracked through agent interactions and outcome monitoring |
| **Support patterns** | Service data product (Observability + Domain modules) | Issue patterns and resolution effectiveness tracked through events in Observability, with structured data in Domain |
| **Sales/Commercial intelligence** | Sales data product (Domain + Prediction modules) | Deal patterns and pricing sensitivity captured in Domain entities and as features in Prediction |

This approach eliminates the staleness problem that plagued distilled insights. Instead of relying on a memory that says "Acme Corp prefers async communication" (which may be outdated), an agent queries the customer data product directly to understand the current state of the relationship.

---

## Bottom-Up Feedback Preserved

The previous framework's "pattern promotion" mechanism — where recurring interaction patterns surfaced process gaps — is preserved through the Observability module:

1. **Observability tracks operational drift**: When data product outcomes diverge from expected patterns, the Observability module records the drift.
2. **Pattern detection agents scan Observability data**: Instead of clustering distilled insights, pattern detection agents analyze event streams and quality metrics across data products.
3. **Gaps surface to Process**: When systematic drift is detected, it creates a Process gap record — the same mechanism, different (and richer) source data.
4. **Systemic gaps trigger Intent review**: If Process gaps accumulate across multiple domains, they signal a need to revisit strategic Intent.

```
Activity (Observability) ──drift detected──> Process gap flagged ──if systemic──> Intent review
```

---

## Governance

| Aspect | Detail |
|--------|--------|
| **Creation** | Data product teams — via AI-Native Data Product deployment lifecycle |
| **Editing** | Managed by data product teams through their deployment lifecycle |
| **Review cycle** | Continuous via Observability. Triggered on data quality alerts, schema changes, agent outcome degradation |
| **Override authority** | Lowest tier in the cascade. Intent and Process override Activity |
| **Audit** | Handled by the Observability module within each data product |
