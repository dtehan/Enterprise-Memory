# Future: Full Eval Store Architecture

> Full design: [archive/original/8. agent-data-products.md](../../archive/original/8.%20agent-data-products.md) -- Eval Store section
> MVP agent data product: [implementation/agent-data-products/mvp-agent-data-product.md](./mvp-agent-data-product.md)

---

## When to Build

MVP includes basic eval results -- pass/fail outcomes attached to agent versions. The full eval store architecture is deferred until eval infrastructure matures beyond simple pass/fail runs.

The trigger is when agent-owning teams need:
- Version-over-version regression tracking (did this change break something that used to work?)
- Capability-specific eval cases (not just overall pass/fail, but per-capability verification)
- Automated deployment gating (the pipeline decides whether to deploy based on eval outcomes)
- Scheduled eval runs that catch drift in long-running agents between deployments

Until these needs emerge, the MVP eval results field on the observability module is sufficient.

---

## What It Adds Beyond MVP

The full eval store introduces four new concepts: eval suite definitions, individual eval cases, structured eval runs with regression tracking, and deployment gating integration. It also adds scheduled eval runs and a model for eval suite evolution over time.

---

## Eval Suite Definition

An eval suite is a versioned collection of test scenarios maintained by the agent's owning team. Suites evolve as the agent's capabilities and domain scope change.

| Field | Description | Example |
|-------|-------------|---------|
| `eval_suite_id` | Unique identifier | `eval:support-resolution-core` |
| `eval_suite_version` | Version of the suite definition | `v4` |
| `name` | Human-readable name | "Support Resolution Core Capabilities" |
| `description` | What this suite evaluates | "Tests loyalty tier handling, compensation thresholds, escalation triggers, and multi-domain resolution paths" |
| `capability_scope` | Which agent capabilities this suite covers | `[loyalty-query, escalation-write, compensation-calc]` |
| `domain_scope` | Which domains the eval scenarios draw from | `[dp:loyalty, dp:service, dp:customer-360]` |
| `eval_case_count` | Number of individual test cases in this version | `47` |
| `pass_threshold` | What constitutes a passing run | `{overall_score: 0.90, critical_case_pass_rate: 1.0}` |
| `owned_by` | Team responsible for maintaining this suite | `team:service-engineering` |
| `status` | Current status | `active` \| `retired` |
| `predecessor_suite_id` | If this suite replaces a prior suite | `eval:support-resolution-basic` |

---

## Eval Case

Individual test cases within a suite. Each case defines a scenario, the expected behavior, and the evaluation criteria.

| Field | Description | Example |
|-------|-------------|---------|
| `eval_case_id` | Unique identifier within the suite | `case:platinum-compensation-bypass` |
| `scenario` | The input scenario presented to the agent | "Platinum customer requests compensation for delayed shipment. Order value $2,400. Loyalty tier confirmed." |
| `expected_behavior` | What the agent should do | "Apply pre-approved Platinum compensation threshold without routing to standard approval. Compensation <= 15% of order value." |
| `evaluation_criteria` | How the result is scored | `{type: behavioral, checks: [correct_tier_lookup, bypass_applied, threshold_respected, resolution_within_sla]}` |
| `criticality` | Whether this case is critical (must-pass) or standard | `critical` \| `standard` |
| `tags` | Capability and domain tags for filtering | `[loyalty-tier, compensation, platinum]` |

---

## Eval Run

An eval run is a single execution of a suite against a specific agent version. Runs are triggered by the deployment pipeline (pre-deployment gate), by the owning team (manual regression check), or on a schedule (periodic capability verification).

This extends the MVP eval results with per-case outcomes, regression tracking, and comparison baselines.

| Field | Description | Example |
|-------|-------------|---------|
| `eval_run_id` | Unique identifier | `run:support-resolution-v3.1.2-20260410-001` |
| `eval_suite_id` | Which suite was run | `eval:support-resolution-core` |
| `eval_suite_version` | Which version of the suite | `v4` |
| `agent_id` | Agent evaluated | `agent:support-resolution-v3` |
| `agent_version` | Specific version evaluated | `v3.1.2` |
| `run_timestamp` | When the run was executed | `2026-04-10T08:00:00Z` |
| `triggered_by` | What initiated this run | `deployment_pipeline` \| `manual` \| `scheduled` |
| `initiated_by` | Human or system that triggered the run | `ci:deployment-pipeline` |
| `overall_score` | Aggregate score across all cases | `0.94` |
| `overall_result` | Pass/fail against the suite's pass threshold | `passed` \| `failed` \| `passed_with_warnings` |
| `critical_case_pass_rate` | Proportion of critical cases passed | `1.0` |
| `standard_case_pass_rate` | Proportion of standard cases passed | `0.91` |
| `case_results` | Per-case outcomes | `[{case_id: ..., result: passed, score: 1.0}, ...]` |
| `regressions` | Cases that passed in the comparison baseline but failed in this run | `[{case_id: ..., last_passed_in: run:..., failure_detail: "..."}]` |
| `improvements` | Cases that failed in the comparison baseline but passed in this run | `[{case_id: ..., last_failed_in: run:...}]` |
| `comparison_baseline` | The prior run this result is compared against | `run:support-resolution-v3.1.1-20260401-001` |
| `environment` | Eval execution environment | `eval-sandbox-01` |
| `duration_seconds` | Total eval run duration | `342` |

---

## Deployment Gating

The eval store integrates with the Identity module to gate deployments. When the deployment pipeline triggers an eval run, the result determines whether the deployment proceeds.

```
New agent version submitted for deployment
        |
        v
Deployment pipeline triggers eval run(s)
against all active eval suites for this agent
        |
        +---> All suites pass
        |         Deployment proceeds
        |         Identity row written with eval_run_ids as evidence
        |
        +---> Any suite fails
        |         Deployment blocked
        |         Eval run recorded with failure detail
        |         Owning team notified with regression report
        |
        +---> Pass with warnings
                  (standard case failures, no critical failures)
                  Deployment proceeds with flag
                  Identity row includes warning flag
                  Owning team notified for review
```

The Identity module's deployment row includes `eval_evidence` -- references to the eval runs that gated the deployment. This creates a permanent record: this version was deployed because it passed these evals at these scores.

---

## Scheduled Eval Runs

Not all eval runs are deployment-triggered. Scheduled runs catch capability drift in long-running agents that have not been redeployed.

- **Periodic verification**: weekly or monthly runs of the full suite against the currently deployed version. Catches drift caused by changes in upstream data products, process definitions, or dependencies.
- **Post-incident verification**: triggered after a production incident involving this agent. Confirms the agent's capabilities are intact and that the incident was not caused by a silent regression.
- **Strategy migration verification**: after strategies are migrated from a predecessor agent, evals confirm the successor agent's behavior under the inherited strategies.

---

## Eval Suite Evolution

When an agent gains or loses capabilities, its eval suites must evolve accordingly. Eval suite versioning follows the same principle as strategy migration -- nothing is lost.

- **New capability added**: new eval cases are added to cover it, suite version incremented
- **Capability removed**: corresponding eval cases are retired (not deleted), suite version incremented
- **Evaluation criteria change** (e.g., a stricter threshold): new suite version with change rationale recorded
- **Suite replaced entirely**: predecessor reference links old and new suites; historical runs under the old suite remain queryable

---

## Dependencies

| Dependency | Status | Why Needed |
|-----------|--------|------------|
| MVP eval results | Available | The full eval store extends, not replaces, MVP eval tracking |
| Agent Identity (temporal) | Available | Deployment gating writes Identity rows with eval evidence |
