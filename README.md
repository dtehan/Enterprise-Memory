# Teradata Autonomous Knowledge Platform

An enterprise memory framework that organizes institutional knowledge for human and AI agent consumption.

---

## Repository Structure

### [concepts/](concepts/) — The Ideas

What the platform is, why each component exists, and the principles that govern it. Start here.

| Doc | Purpose |
|-----|---------|
| [1-platform-overview.md](concepts/1-platform-overview.md) | The four components, vertical cascade, feedback loops, scoping, phased adoption |
| [2-intent.md](concepts/2-intent.md) | Strategic Identity: values, objectives, tradeoffs, red lines |
| [3-process.md](concepts/3-process.md) | Operational Design: prescriptive vs descriptive, gap tracking, tacit/cultural/negative knowledge |
| [4-activity.md](concepts/4-activity.md) | Data Foundation: AI-Native Data Products and the six-module architecture |
| [5-collaboration.md](concepts/5-collaboration.md) | Organic Evolution: work-in-progress, skill advertisements, agent-suggested connections |
| [6-working-memory.md](concepts/6-working-memory.md) | Performance tier: in-flight agent state, three-tier architecture, consolidation |
| [7-agents.md](concepts/7-agents.md) | Agent classes, read/write boundaries, intersection rule, specialist roles |
| [8-agent-data-products.md](concepts/8-agent-data-products.md) | Why agent data is separate from domain data, module architecture |
| [9-design-principles.md](concepts/9-design-principles.md) | 12 cross-cutting principles that make this framework distinctive |

### [implementation/](implementation/) — How to Build It

Implementation specifications with clear MVP vs future phasing. Each future capability includes the trigger condition for when to build it.

See [implementation/README.md](implementation/README.md) for the full roadmap and build order.

### [archive/original/](archive/original/) — Original Documents

The original monolithic documentation, preserved for reference.

---

## Core Architecture at a Glance

```
  VERTICAL CASCADE                    PARALLEL LAYER

+------------------+           +------------------+
|     INTENT       |           |  COLLABORATION   |
|  "Who we are"    |           |  "Who is working |
+--------+---------+           |   on what"       |
         |                     +------------------+
         | shapes                      |
         v                             | connects across
+------------------+                   | all components
|     PROCESS      |<-----------------+
|  "How we operate"|
+--------+---------+
         |
         | reflected in
         v
+------------------+
|    ACTIVITY      |
|  "What is        |
|   happening"     |
+--------+---------+
         |
         | consolidation
         v
+------------------+
| WORKING MEMORY   |
|  "What agents    |
|   hold now"      |
+------------------+
```

**Three agent classes** operate across these components:
- **Execution** — does work, writes to working memory only
- **Consolidation** — promotes task observations into Activity
- **Alignment** — compares Activity against Process, surfaces gaps
