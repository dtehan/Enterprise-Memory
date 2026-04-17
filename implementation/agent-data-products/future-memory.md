# Future: Agent Memory — Numeric Confidence and Decay

> MVP agent data product (includes Memory module): [implementation/agent-data-products/mvp-agent-data-product.md](./mvp-agent-data-product.md)
> Full design: [archive/original/8. agent-data-products.md](../../archive/original/8.%20agent-data-products.md) -- Memory module section

---

## When to Build

The MVP Memory module uses the platform's standard strength model: reinforcement count + diversity flag + TTL. This is sufficient when strategy volume is low and binary trust signals (reinforced or not, diverse or not, expired or not) are adequate for task initialization.

The trigger for upgrading is when strategy volume grows large enough that agents need finer-grained discrimination between strategies — when "reinforced 47 times across diverse domains" and "reinforced 12 times in one domain" both pass the TTL threshold but should carry meaningfully different weight during task initialization.

---

## What Changes

The upgrade replaces three MVP fields with their numeric equivalents:

| MVP Field | Future Field | Change |
|-----------|-------------|--------|
| `reinforcement_count` | `reinforcement_count` | Retained as-is |
| `diversity_flag` | `diversity_score` | Boolean → numeric (0.0–1.0), measuring breadth across domains and independent sources |
| `ttl_days` | `decay_rate` | Fixed expiration → continuous per-day confidence decay |
| *(none)* | `confidence_score` | New: calculated confidence incorporating reinforcement, diversity, recency, and decay |

---

## Extended Schema

These fields replace or extend the MVP Memory schema fields. All other MVP fields (`strategy_id`, `strategy_type`, `content`, `derived_from`, `domain_scope`, `last_reinforced_at`, `status`, `migrated_from`) remain unchanged.

| Field | Description | Example |
|-------|-------------|---------|
| `confidence_score` | Calculated confidence per the numeric strength model | `0.86` |
| `diversity_score` | Numeric measure of how broadly the strategy has been confirmed | `0.72` |
| `decay_rate` | Per-day confidence decay when not reinforced | `0.001` |

---

## Dependencies

| Dependency | Status | Why Needed |
|-----------|--------|------------|
| MVP Memory module | Available | Base schema and strategy records to upgrade |
| Numeric confidence model | Required | Confidence scores and decay rates require a defined strength model beyond count + flag + TTL |
