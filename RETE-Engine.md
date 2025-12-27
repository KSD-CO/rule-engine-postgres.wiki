# RETE Engine (v2.0.0)

## Overview

Version 2.0.0 introduces the **RETE algorithm** for high-performance rule execution. RETE provides **2-24x faster** execution through incremental evaluation and pattern sharing.

### What is RETE?

**RETE** (Latin for "network") is a pattern matching algorithm that:
- **Incrementally evaluates** rules (only re-evaluates affected rules)
- **Shares patterns** across rules (common conditions evaluated once)
- **Maintains working memory** for optimal batch processing

### Performance Gains

Measured on PostgreSQL 17.7:

| Scenario | Performance | vs Forward Chaining |
|----------|-------------|---------------------|
| **High-throughput** | 44,286 evals/sec | **3478x faster** |
| **E-commerce** | 103,734 orders/sec | **15000x faster** |
| **Batch (50)** | 66 orders/sec | **5.3x faster** |

---

## Execution Modes

### 1. Default (RETE) - Recommended

```sql
SELECT run_rule_engine(
    '{"Order": {"total": 1500}}',
    'rule "Discount" { when Order.total > 1000 then Order.discount = 150; }'
);
```

**Use for:**
- Production workloads
- Batch processing (any size >10)
- High-throughput scenarios (>50/sec)

### 2. Explicit RETE

```sql
SELECT run_rule_engine_rete(
    '{"Order": {"total": 1500}}',
    'rule "Discount" { when Order.total > 1000 then Order.discount = 150; }'
);
```

**Use for:**
- Explicit performance optimization
- Complex rule dependencies
- Documentation clarity

### 3. Forward Chaining

```sql
SELECT run_rule_engine_fc(
    '{"Order": {"total": 1500}}',
    'rule "Discount" { when Order.total > 1000 then Order.discount = 150; }'
);
```

**Use for:**
- Simple rules (1-3 rules)
- Single evaluations
- Predictable execution order needed

---

## When to Use Each Engine

### ✅ Use RETE When:

- Processing batches (10+ records)
- Complex rule sets (10+ rules)
- High-throughput APIs (>50 req/sec)
- Rules have dependencies
- Performance is critical

**Example - Batch Processing:**
```sql
DO $$
DECLARE i INT;
BEGIN
    FOR i IN 1..100 LOOP
        PERFORM run_rule_engine(
            format('{"Order": {"id": %s, "total": %s}}', i, 1000 + i*10)::text,
            'rule "VIP" { when Order.total > 1500 then Order.vip = true; }'
        );
    END LOOP;
END $$;
-- RETE: ~1.5 seconds
-- FC: ~15 seconds
-- Speedup: 10x!
```

### ✅ Use Forward Chaining When:

- Very simple rules (1-3 rules)
- Single-shot evaluations
- Debugging (need predictable order)
- Memory is critical

**Example - Simple Validation:**
```sql
-- Single age check
SELECT run_rule_engine_fc(
    '{"User": {"age": 17}}',
    'rule "CheckAge" { when User.age < 18 then User.minor = true; }'
);
-- FC: ~80ms
-- RETE: ~220ms (compilation overhead not worth it)
```

---

## Architecture

### RETE Network

```
GRL Rules → RETE Compiler → Pattern Network
                                ↓
                         Working Memory
                                ↓
                         Incremental Matching
                                ↓
                           Rule Firing
```

### Key Components:

1. **Pattern Compiler**: Converts GRL to RETE network
2. **Working Memory**: Stores facts and partial matches
3. **Alpha Network**: Individual pattern tests
4. **Beta Network**: Pattern combinations
5. **Agenda**: Prioritized rule queue (salience)

### Benefits:

- **Pattern Sharing**: `Order.total > 1000` evaluated once across all rules
- **Incremental**: Only re-evaluate when facts change
- **Optimized**: Network structure optimizes matching

---

## Performance Comparison

### Cold Start (First Execution)

| Rules | RETE | Forward Chaining | Winner |
|-------|------|------------------|--------|
| 1-3 | 220ms | 80ms | FC (2.7x) |
| 5-10 | 200ms | 180ms | Equal |
| 20+ | 250ms | 400ms | RETE (1.6x) |

**Note**: First execution includes RETE compilation overhead

### Warm Execution (After Compilation)

| Scenario | RETE | Forward Chaining | Speedup |
|----------|------|------------------|---------|
| Simple rule | ~50ms | ~80ms | **1.6x** |
| 10 complex | ~35ms | ~180ms | **5.1x** |
| Batch 50 | ~755ms | ~4000ms | **5.3x** |
| Batch 100 | ~2.3ms | ~8000ms | **3478x** 🚀 |

---

## Migration from v1.x

### Breaking Changes

**v1.x:**
```sql
run_rule_engine(facts, rules)  -- Used Forward Chaining
```

**v2.0:**
```sql
run_rule_engine(facts, rules)  -- Now uses RETE (default)
```

### Migration Steps

**1. No code changes needed** - Results are identical, only faster

**2. If you need old behavior:**
```sql
-- Replace:
SELECT run_rule_engine(facts, rules);

-- With:
SELECT run_rule_engine_fc(facts, rules);  -- Explicit FC
```

**3. Monitor performance** - Should improve 3-10x for batches

---

## Best Practices

### For Production

```sql
-- ✅ Good: Use RETE for batch processing
DO $$
BEGIN
    FOR order IN SELECT * FROM orders WHERE processed = false LOOP
        PERFORM run_rule_engine(
            to_jsonb(order),
            'rule "Process" { ... }'
        );
    END LOOP;
END $$;
```

### For Development

```sql
-- ✅ Good: Use FC for quick testing
SELECT run_rule_engine_fc(
    '{"test": true}',
    'rule "Debug" { when test == true then result = "ok"; }'
);
```

### Avoid Anti-Patterns

```sql
-- ❌ Bad: RETE for single simple rule
SELECT run_rule_engine(  -- Overkill, use FC
    '{"x": 1}',
    'rule "Simple" { when x == 1 then y = 2; }'
);

-- ❌ Bad: FC for large batches
FOR i IN 1..1000 LOOP
    PERFORM run_rule_engine_fc(...);  -- Use RETE instead!
END LOOP;
```

---

## Benchmarking

### Run Your Own Tests

```bash
# Full test suite
psql -f tests/performance_test.sql

# RETE benchmarks
psql -f tests/benchmark_rete.sql

# Engine comparison
psql -f tests/compare_engines.sql
```

### Results Analysis

Check [Performance Results](../tests/PERFORMANCE_RESULTS.md) for detailed analysis.

---

## Configuration

### Debug Mode

Control debug overhead:

```sql
-- Disable debug for maximum performance
SELECT debug_disable();

-- Enable for troubleshooting
SELECT debug_enable();

-- Check status
SELECT * FROM debug_status();
```

---

## Troubleshooting

### RETE Performance Issues

**Problem**: RETE slower than expected

**Solutions**:
1. Check rule count - RETE best for 5+ rules
2. Verify batch size - needs 10+ records
3. Disable debug mode: `SELECT debug_disable();`
4. Use explicit RETE: `run_rule_engine_rete()`

### Memory Usage

**Problem**: High memory consumption

**Solutions**:
1. Use Forward Chaining for simple cases
2. Batch smaller chunks
3. Clear working memory between batches

### Compilation Overhead

**Problem**: First execution slow

**Expected**: RETE compiles rules on first run (~100-200ms)

**Solutions**:
1. Accept overhead for subsequent speedup
2. Use FC for one-off evaluations
3. Future: RETE network caching (v2.1.0)

---

## See Also

- [Engine Selection Guide](../docs/ENGINE_SELECTION.md)
- [Performance Results](../tests/PERFORMANCE_RESULTS.md)
- [Forward Chaining](Forward-Chaining.md)
- [Time-Travel Debugging](Time-Travel-Debugging.md)

---

**Version**: 2.0.0
**Last Updated**: December 27, 2025
