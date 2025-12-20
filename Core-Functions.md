# Core Functions API Reference

Core rule execution functions for forward and backward chaining.

## Overview

The rule engine provides two primary execution modes:

- **Forward Chaining** (`run_rule_engine`) - Data-driven rule execution
- **Backward Chaining** (`query_backward_chaining`, `rule_can_prove_by_name`) - Goal-driven reasoning

## Forward Chaining

### run_rule_engine

Execute rules using forward chaining (data-driven).

**Signature:**
```sql
run_rule_engine(
    grl_code TEXT,
    input_json TEXT
) RETURNS TEXT
```

**Parameters:**
- `grl_code` - GRL rule definitions
- `input_json` - Input facts as JSON string

**Returns:** Modified facts as JSON string

**Example:**
```sql
SELECT run_rule_engine(
    'rule "VolumeDiscount" {
        when Customer.orderTotal > 1000
        then Customer.discountPercent = 10;
    }',
    '{"Customer": {"orderTotal": 2500}}'
)::jsonb;
```

**Result:**
```json
{
  "Customer": {
    "orderTotal": 2500,
    "discountPercent": 10
  }
}
```

**Use Cases:**
- One-time rule execution
- Testing and debugging
- Simple rules without versioning

**Performance Note:**
⚠️ This function compiles GRL on every call. For production use, prefer `rule_execute_by_name()` which uses pre-compiled rules.

### rule_execute_by_name

Execute a stored rule from the repository (recommended for production).

**Signature:**
```sql
rule_execute_by_name(
    rule_name TEXT,
    input_json TEXT,
    params JSONB DEFAULT NULL
) RETURNS TEXT
```

**Parameters:**
- `rule_name` - Name of stored rule
- `input_json` - Input facts as JSON string
- `params` - Optional parameters (version, tags)

**Returns:** Modified facts as JSON string

**Example:**
```sql
-- Save rule first
SELECT rule_save(
    'discount_rules',
    'rule "VolumeDiscount" {
        when Customer.orderTotal > 1000
        then Customer.discountPercent = 10;
    }',
    '1.0.0',
    'Customer discount rules',
    'Initial version'
);

-- Execute stored rule (fast, cached)
SELECT rule_execute_by_name(
    'discount_rules',
    '{"Customer": {"orderTotal": 2500}}',
    NULL
)::jsonb;
```

**With Version Selection:**
```sql
SELECT rule_execute_by_name(
    'discount_rules',
    '{"Customer": {"orderTotal": 2500}}',
    '{"version": "1.0.0"}'::JSONB
)::jsonb;
```

**Performance:**
✅ 10-50x faster than `run_rule_engine()` due to pre-compilation and caching.

See [Repository Functions](Repository-Functions) for full repository API.

## Backward Chaining

### query_backward_chaining

Query if a goal can be proven using backward chaining (goal-driven).

**Signature:**
```sql
query_backward_chaining(
    grl_code TEXT,
    input_json TEXT,
    goal TEXT
) RETURNS BOOLEAN
```

**Parameters:**
- `grl_code` - GRL rule definitions
- `input_json` - Known facts as JSON string
- `goal` - Goal to prove (e.g., `User.CanVote == true`)

**Returns:** `TRUE` if goal can be proven, `FALSE` otherwise

**Example:**
```sql
SELECT query_backward_chaining(
    'rule "VotingAge" {
        when User.Age >= 18
        then User.CanVote = true;
    }',
    '{"User": {"Age": 25}}',
    'User.CanVote == true'
);
-- Returns: true

SELECT query_backward_chaining(
    'rule "VotingAge" {
        when User.Age >= 18
        then User.CanVote = true;
    }',
    '{"User": {"Age": 16}}',
    'User.CanVote == true'
);
-- Returns: false
```

**Use Cases:**
- Eligibility checks ("Can this user...?")
- Permission verification
- Conditional logic gates
- Policy compliance validation

### rule_can_prove_by_name

Query if a goal can be proven using a stored rule (recommended for production).

**Signature:**
```sql
rule_can_prove_by_name(
    rule_name TEXT,
    input_json TEXT,
    goal TEXT,
    params JSONB DEFAULT NULL
) RETURNS BOOLEAN
```

**Parameters:**
- `rule_name` - Name of stored rule
- `input_json` - Known facts as JSON string
- `goal` - Goal to prove
- `params` - Optional parameters (version, tags)

**Returns:** `TRUE` if goal can be proven, `FALSE` otherwise

**Example:**
```sql
-- Save eligibility rules
SELECT rule_save(
    'eligibility_rules',
    'rule "CanVote" {
        when User.Age >= 18
        then User.CanVote = true;
    }
    rule "CanDrinkAlcohol" {
        when User.Age >= 21
        then User.CanDrinkAlcohol = true;
    }',
    '1.0.0',
    'User eligibility rules',
    'Initial version'
);

-- Query: Can user vote?
SELECT rule_can_prove_by_name(
    'eligibility_rules',
    '{"User": {"Age": 19}}',
    'User.CanVote == true',
    NULL
);
-- Returns: true

-- Query: Can user drink?
SELECT rule_can_prove_by_name(
    'eligibility_rules',
    '{"User": {"Age": 19}}',
    'User.CanDrinkAlcohol == true',
    NULL
);
-- Returns: false
```

**With Proof Trace:**

For debugging, use `rule_prove_with_trace_by_name()` to get detailed reasoning:

```sql
SELECT rule_prove_with_trace_by_name(
    'eligibility_rules',
    '{"User": {"Age": 25}}',
    'User.CanVote == true',
    NULL
)::jsonb;
```

**Result:**
```json
{
  "goal_proven": true,
  "rules_fired": ["CanVote"],
  "trace": [
    {
      "rule": "CanVote",
      "condition": "User.Age >= 18",
      "matched": true,
      "result": "User.CanVote = true"
    }
  ]
}
```

See [Backward Chaining](Backward-Chaining) for detailed guide.

## Version Management

### rule_engine_version

Get the current extension version.

**Signature:**
```sql
rule_engine_version() RETURNS TEXT
```

**Example:**
```sql
SELECT rule_engine_version();
-- Returns: "1.6.0"
```

## Health Check

### rule_engine_health

Check extension health and dependencies.

**Signature:**
```sql
rule_engine_health() RETURNS JSONB
```

**Example:**
```sql
SELECT rule_engine_health();
```

**Result:**
```json
{
  "status": "healthy",
  "version": "1.6.0",
  "dependencies": {
    "pgcrypto": "installed",
    "rust-rule-engine": "1.8"
  },
  "repository": {
    "total_rules": 42,
    "active_rules": 40
  },
  "webhooks": {
    "total_webhooks": 5,
    "healthy_webhooks": 5
  },
  "datasources": {
    "total_datasources": 3,
    "cache_hit_rate": 0.87
  }
}
```

## Performance Utilities

### rule_execution_stats

Get execution statistics for rules.

**Signature:**
```sql
rule_execution_stats(
    rule_name TEXT DEFAULT NULL,
    hours_back INT DEFAULT 24
) RETURNS TABLE (
    rule_name TEXT,
    total_executions BIGINT,
    avg_duration_ms NUMERIC,
    max_duration_ms NUMERIC,
    min_duration_ms NUMERIC,
    success_count BIGINT,
    failure_count BIGINT
)
```

**Example:**
```sql
-- Stats for all rules in last 24 hours
SELECT * FROM rule_execution_stats(NULL, 24);

-- Stats for specific rule in last 7 days
SELECT * FROM rule_execution_stats('discount_rules', 168);
```

## Comparison: Repository vs Direct Execution

| Feature | `run_rule_engine()` | `rule_execute_by_name()` |
|---------|---------------------|-------------------------|
| **Performance** | Slow (compiles every time) | Fast (pre-compiled) |
| **Versioning** | ❌ No | ✅ Yes (semantic versioning) |
| **Audit Trail** | ❌ No | ✅ Yes (full history) |
| **Use Case** | Testing, one-off | Production, repeated execution |
| **Typical Latency** | 10-50ms | 0.1-5ms |
| **Best For** | Development | Production |

**Recommendation:** Use repository functions (`rule_execute_by_name`, `rule_can_prove_by_name`) for all production workloads.

## Error Handling

All core functions raise PostgreSQL errors on failure:

```sql
-- Invalid JSON
SELECT run_rule_engine(
    'rule "Test" { when true then X = 1; }',
    '{invalid json}'
);
-- ERROR:  Invalid JSON input: expected value at line 1 column 1

-- Invalid GRL syntax
SELECT run_rule_engine(
    'rule "Test" { when X > then Y = 1; }',
    '{}'
);
-- ERROR:  GRL syntax error: unexpected token at line 1 column 20

-- Rule not found
SELECT rule_execute_by_name('nonexistent_rule', '{}', NULL);
-- ERROR:  Rule 'nonexistent_rule' not found
```

**Error Handling in PL/pgSQL:**
```sql
DO $$
DECLARE
    result TEXT;
BEGIN
    result := rule_execute_by_name('my_rule', '{}', NULL);
EXCEPTION
    WHEN OTHERS THEN
        RAISE NOTICE 'Rule execution failed: %', SQLERRM;
END;
$$;
```

## Input Validation

### JSON Input Limits

```sql
-- Maximum JSON size: 1 MB (configurable)
SELECT run_rule_engine(
    'rule "Test" { when true then X = 1; }',
    repeat('{"data":"x"}', 100000)  -- > 1 MB
);
-- ERROR:  Input JSON exceeds maximum size (1048576 bytes)
```

### GRL Code Limits

```sql
-- Maximum GRL code size: 1 MB (configurable)
SELECT run_rule_engine(
    repeat('rule "Test" { when true then X = 1; }', 10000),  -- > 1 MB
    '{}'
);
-- ERROR:  GRL code exceeds maximum size (1048576 bytes)
```

See [Configuration](Configuration) for limit settings.

## Security Considerations

1. **SQL Injection Prevention**: All functions use parameterized queries internally
2. **JSON Validation**: Input JSON is validated before execution
3. **GRL Sandbox**: Rules execute in isolated context, cannot access system resources
4. **Resource Limits**: Execution time, memory, and complexity limits enforced

**Safe Usage:**
```sql
-- User-provided input is safe
SELECT rule_execute_by_name(
    'user_rules',
    user_input_json,  -- Validated internally
    NULL
);
```

**Unsafe Patterns to Avoid:**
```sql
-- DON'T construct GRL from user input
SELECT run_rule_engine(
    'rule "UserRule" { ' || user_input_grl || ' }',  -- ❌ DANGEROUS
    '{}'
);

-- DO store user rules in repository with validation
SELECT rule_save(
    'user_rule_' || user_id,
    user_input_grl,  -- Validated by rule_save()
    '1.0.0',
    'User-defined rule',
    'Created by user'
);
```

## Examples

### Simple Discount Rule

```sql
SELECT run_rule_engine(
    'rule "Discount" {
        when Order.total > 100
        then Order.discount = Order.total * 0.1;
             Order.finalAmount = Order.total - Order.discount;
    }',
    '{"Order": {"total": 150}}'
)::jsonb;
```

**Result:**
```json
{
  "Order": {
    "total": 150,
    "discount": 15,
    "finalAmount": 135
  }
}
```

### Multiple Rules with Salience

```sql
SELECT run_rule_engine(
    'rule "CheckInventory" {
        salience 100;
        when Product.stock == 0
        then Order.rejected = true;
             Order.reason = "Out of stock";
    }
    rule "ApplyDiscount" {
        salience 10;
        when Order.total > 100
        then Order.discount = 10;
    }',
    '{"Product": {"stock": 5}, "Order": {"total": 150}}'
)::jsonb;
```

**Result:**
```json
{
  "Product": {"stock": 5},
  "Order": {
    "total": 150,
    "discount": 10
  }
}
```

### Eligibility Check

```sql
SELECT query_backward_chaining(
    'rule "SeniorDiscount" {
        when Customer.age >= 65
        then Customer.qualifiesForSeniorDiscount = true;
    }
    rule "StudentDiscount" {
        when Customer.isStudent == true
        then Customer.qualifiesForStudentDiscount = true;
    }',
    '{"Customer": {"age": 70, "isStudent": false}}',
    'Customer.qualifiesForSeniorDiscount == true'
);
-- Returns: true
```

## What's Next?

- **[Repository Functions](Repository-Functions)** - Rule versioning and management
- **[Forward Chaining](Forward-Chaining)** - Data-driven rule execution guide
- **[Backward Chaining](Backward-Chaining)** - Goal-driven reasoning guide
- **[GRL Syntax](GRL-Syntax)** - Rule language reference

---

**Previous**: [Data Source Functions](Data-Source-Functions) | **Next**: [Repository Functions](Repository-Functions) →
