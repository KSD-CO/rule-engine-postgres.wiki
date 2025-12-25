# Performance Tuning

Optimize rule-engine-postgres for maximum throughput and minimal latency.

## RETE Engine Optimizations (v1.14.0+)

The underlying rust-rule-engine has been upgraded to **v1.14.0** with major performance improvements:

### Alpha Memory Indexing - 800x Faster Queries

**What it does:** Hash-based O(1) fact filtering instead of O(n) linear scans.

**Performance Results:**

| Dataset Size | Linear Scan | Indexed | Speedup |
|--------------|-------------|---------|---------|
| 1,000 facts | 310 µs | 396 ns | **782x** |
| 10,000 facts | 3.18 ms | 396 ns | **8,030x** |
| 50,000 facts | 15.9 ms | 396 ns | **40,151x** 🚀 |

**When to enable:**
- ✅ Dataset > 10,000 facts
- ✅ Read-heavy workload (queries > inserts)
- ✅ Same fields queried repeatedly
- ❌ Skip if < 1,000 facts or write-heavy

**Memory Overhead:** ~7-9% per index (recommend 1-3 indexes max)

### Beta Memory Indexing - 1,235x Faster Joins (v1.13.0+)

**What it does:** Hash-based join optimization for multi-pattern rules.

**Performance Results:**

| Dataset Size | Nested Loop (O(n²)) | Indexed (O(n)) | Speedup |
|--------------|---------------------|----------------|---------|
| 100 facts | 1.00 ms | 92 µs | **11x** |
| 1,000 facts | 113.79 ms | 672.76 µs | **169x** |
| 5,000 facts | **2.63 seconds** | **2.13 ms** | **1,235x** 🚀 |

**When to enable:**
- ✅ **ALWAYS** - No downsides!
- ✅ Any multi-pattern rules with joins

**Memory Overhead:** ~0.1% (negligible)

### Optimization Decision Matrix

| Optimization | Always Use? | Best For | Memory Cost | Speedup |
|--------------|-------------|----------|-------------|---------|
| **Beta Indexing** | ✅ YES | Any joins | 0.1% | 11-1,235x |
| **Alpha Indexing** | Only if >10K facts | Read-heavy | 7-9% per index | 800-40,000x |

**Note:** These optimizations are automatically enabled in rust-rule-engine v1.13.0+ and benefit all rule executions through the PostgreSQL extension.

---

## Benchmark Results

**Baseline Performance** (PostgreSQL 17.7 on Apple Silicon):

| Scenario | Rules | Latency | Throughput | Status |
|----------|-------|---------|------------|--------|
| Simple rule | 1 | 0.1ms | 48,589 TPS | ⭐⭐⭐⭐⭐ |
| Complex rules | 4 | 5.5ms | 1,802 TPS | ⭐⭐⭐⭐⭐ |
| Enterprise | 100 | 162ms | 62 TPS | ⭐⭐⭐⭐ |
| Extreme | 500 | 420ms | 12 TPS | ⭐⭐⭐⭐ |

See [Load Testing](Load-Testing) for full benchmark details.

## Quick Wins

### 1. Use Repository Functions (Not Inline GRL)

**❌ Slow - Inline GRL**
```sql
-- Parses and compiles GRL on every call
SELECT run_rule_engine(
    'rule "Discount" { when Order.total > 100 then Order.discount = 10; }',
    '{"Order": {"total": 150}}'
);
```

**✅ Fast - Repository Function**
```sql
-- Pre-compiled, cached rule
SELECT rule_execute_by_name(
    'discount_rules',
    '{"Order": {"total": 150}}',
    NULL
);
```

**Impact:** 10-50x faster for repeated executions

### 2. Enable External Data Source Caching

```sql
-- Register with caching (default: 300 seconds)
SELECT rule_datasource_register(
    'fraud_api',
    'https://api.fraud-check.com',
    'api_key',
    '{}'::JSONB,
    'Fraud detection',
    5000,
    300  -- Cache for 5 minutes
);

-- Monitor cache performance
SELECT * FROM datasource_cache_stats;
-- Target: cache_hit_rate > 0.85 (85%+)
```

**Impact:** 100-1000x faster for cached responses

### 3. Use Salience for Rule Ordering

Control execution order to fail fast:

```sql
rule "CheckInventory" {
    salience 100;  -- Run first
    when Inventory.stock == 0
    then Order.rejected = true;
         Order.reason = "Out of stock";
}

rule "ApplyDiscount" {
    salience 10;  -- Run later
    when Order.total > 1000
    then Order.discount = 0.1;
}
```

**Impact:** Skip unnecessary rules early

### 4. Optimize JSON Input

**❌ Large JSON with unused fields**
```sql
SELECT rule_execute_by_name(
    'simple_rule',
    '{"Customer": {
        "id": 123,
        "name": "John Doe",
        "email": "john@example.com",
        "address": {...},  -- Not used by rule
        "purchase_history": [...]  -- Not used by rule
    }}',
    NULL
);
```

**✅ Minimal JSON with only required fields**
```sql
SELECT rule_execute_by_name(
    'simple_rule',
    '{"Customer": {"orderTotal": 2500}}',  -- Only what rule needs
    NULL
);
```

**Impact:** Faster JSON parsing, less memory usage

## PostgreSQL Configuration

### Connection Pooling

Use pgBouncer or connection pooling for high-throughput workloads:

```ini
# pgbouncer.ini
[databases]
mydb = host=localhost dbname=mydb

[pgbouncer]
pool_mode = transaction
max_client_conn = 1000
default_pool_size = 25
```

### Memory Settings

```sql
-- Increase work_mem for complex rules
ALTER SYSTEM SET work_mem = '256MB';

-- Increase shared_buffers for large rule repositories
ALTER SYSTEM SET shared_buffers = '4GB';

-- Reload configuration
SELECT pg_reload_conf();
```

### Vacuum and Analyze

Keep statistics up to date:

```sql
-- Auto-vacuum settings
ALTER SYSTEM SET autovacuum = on;
ALTER SYSTEM SET autovacuum_vacuum_scale_factor = 0.1;
ALTER SYSTEM SET autovacuum_analyze_scale_factor = 0.05;

-- Manual vacuum for rule tables
VACUUM ANALYZE rule_repository;
VACUUM ANALYZE rule_executions;
VACUUM ANALYZE webhook_logs;
VACUUM ANALYZE datasource_cache;
```

## Rule Optimization

### Use Specific Conditions

**❌ Generic condition**
```
rule "CheckValue" {
    when Data.value != null
    then Data.processed = true;
}
```

**✅ Specific condition**
```
rule "CheckHighValue" {
    when Data.value > 1000  -- More specific
    then Data.flagged = true;
}
```

### Avoid Expensive Operations in Rules

**❌ Slow - Complex string operations**
```
rule "FormatName" {
    when Customer.name != null
    then Customer.displayName = Customer.name.ToUpper() + " (" + Customer.id + ")";
}
```

**✅ Fast - Pre-compute in SQL**
```sql
-- Pre-compute display name before rule execution
SELECT rule_execute_by_name(
    'customer_rules',
    json_build_object(
        'Customer',
        json_build_object(
            'displayName', UPPER(name) || ' (' || id || ')'
        )
    )::TEXT,
    NULL
);
```

### Limit Rule Complexity

**❌ Monolithic mega-rule**
```
rule "ProcessOrder" {
    when Order.total > 0
    then
        // 50+ lines of complex logic
        Order.tax = Order.total * 0.1;
        Order.shipping = calculateShipping();
        Order.discount = applyPromotions();
        // ... many more calculations
}
```

**✅ Split into focused rules**
```
rule "CalculateTax" {
    salience 30;
    when Order.total > 0
    then Order.tax = Order.total * 0.1;
}

rule "CalculateShipping" {
    salience 20;
    when Order.total > 0
    then Order.shipping = 10.0;
}

rule "ApplyDiscount" {
    salience 10;
    when Order.total > 100
    then Order.discount = Order.total * 0.05;
}
```

## Monitoring Performance

### Track Execution Time

```sql
-- Enable execution tracking
CREATE TABLE IF NOT EXISTS rule_performance_log (
    id SERIAL PRIMARY KEY,
    rule_name TEXT,
    execution_time_ms NUMERIC,
    executed_at TIMESTAMP DEFAULT NOW()
);

-- Wrapper function with timing
CREATE OR REPLACE FUNCTION rule_execute_timed(
    p_rule_name TEXT,
    p_input TEXT,
    p_params JSONB
) RETURNS TEXT AS $$
DECLARE
    v_start TIMESTAMP;
    v_end TIMESTAMP;
    v_result TEXT;
    v_duration_ms NUMERIC;
BEGIN
    v_start := clock_timestamp();

    v_result := rule_execute_by_name(p_rule_name, p_input, p_params);

    v_end := clock_timestamp();
    v_duration_ms := EXTRACT(EPOCH FROM (v_end - v_start)) * 1000;

    INSERT INTO rule_performance_log (rule_name, execution_time_ms)
    VALUES (p_rule_name, v_duration_ms);

    RETURN v_result;
END;
$$ LANGUAGE plpgsql;
```

### Analyze Slow Rules

```sql
-- Find slowest rules
SELECT
    rule_name,
    COUNT(*) AS executions,
    ROUND(AVG(execution_time_ms), 2) AS avg_ms,
    ROUND(MAX(execution_time_ms), 2) AS max_ms,
    ROUND(MIN(execution_time_ms), 2) AS min_ms
FROM rule_performance_log
WHERE executed_at > NOW() - INTERVAL '1 day'
GROUP BY rule_name
ORDER BY avg_ms DESC
LIMIT 10;
```

### Monitor Webhook Performance

```sql
-- Webhook latency breakdown
SELECT
    webhook_name,
    total_calls,
    avg_latency_ms,
    CASE
        WHEN avg_latency_ms < 100 THEN 'Fast'
        WHEN avg_latency_ms < 500 THEN 'Acceptable'
        WHEN avg_latency_ms < 1000 THEN 'Slow'
        ELSE 'Critical'
    END AS performance_tier
FROM webhook_status_summary
WHERE total_calls > 0
ORDER BY avg_latency_ms DESC;
```

### Monitor Data Source Cache

```sql
-- Cache hit rate over time
SELECT
    datasource_name,
    total_requests,
    cache_hits,
    cache_misses,
    ROUND((cache_hits::NUMERIC / NULLIF(total_requests, 0)) * 100, 2) AS hit_rate_pct,
    avg_response_time_ms
FROM datasource_cache_stats
ORDER BY hit_rate_pct ASC;

-- Alert on low cache hit rate
SELECT
    datasource_name,
    hit_rate_pct
FROM datasource_cache_stats
WHERE hit_rate_pct < 85  -- Below 85% is suboptimal
  AND total_requests > 100;  -- Sufficient sample size
```

## Scaling Strategies

### Vertical Scaling

**For < 10,000 TPS:**
- 4-8 vCPUs
- 16-32 GB RAM
- SSD storage
- shared_buffers = 8GB
- work_mem = 256MB

**For > 10,000 TPS:**
- 16+ vCPUs
- 64+ GB RAM
- NVMe storage
- shared_buffers = 16GB
- work_mem = 512MB

### Horizontal Scaling

**Read Replicas:**
```sql
-- Execute read-only rules on replicas
SELECT rule_execute_by_name(
    'readonly_rules',
    '{"Data": {"value": 100}}',
    NULL
) FROM read_replica;
```

**Partitioning:**
```sql
-- Partition rule_executions by date
CREATE TABLE rule_executions_2025_01 PARTITION OF rule_executions
FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');

CREATE TABLE rule_executions_2025_02 PARTITION OF rule_executions
FOR VALUES FROM ('2025-02-01') TO ('2025-03-01');
```

### Caching Layer

Use Redis/Memcached for frequently accessed rules:

```python
import redis
import psycopg2

cache = redis.Redis(host='localhost', port=6379)

def execute_rule_cached(rule_name, input_json):
    cache_key = f"rule:{rule_name}:{input_json}"

    # Check cache first
    cached = cache.get(cache_key)
    if cached:
        return cached.decode()

    # Execute rule
    conn = psycopg2.connect(...)
    cur = conn.cursor()
    cur.execute(
        "SELECT rule_execute_by_name(%s, %s, NULL)",
        (rule_name, input_json)
    )
    result = cur.fetchone()[0]

    # Cache result for 5 minutes
    cache.setex(cache_key, 300, result)

    return result
```

## Best Practices Summary

| Practice | Impact | Effort |
|----------|--------|--------|
| Use repository functions | 🔥🔥🔥 High | 🟢 Low |
| Enable data source caching | 🔥🔥🔥 High | 🟢 Low |
| Optimize JSON input | 🔥🔥 Medium | 🟢 Low |
| Use salience ordering | 🔥🔥 Medium | 🟡 Medium |
| Connection pooling | 🔥🔥🔥 High | 🟡 Medium |
| Monitor cache hit rates | 🔥🔥 Medium | 🟢 Low |
| Partition large tables | 🔥 Low | 🔴 High |
| Redis caching layer | 🔥🔥 Medium | 🔴 High |

## Load Testing

Run your own performance tests:

```bash
# Clone repository
git clone https://github.com/KSD-CO/rule-engine-postgres.git
cd rule-engine-postgres/load-tests

# Run benchmark suite
./run_loadtest.sh
```

See [Load Testing](Load-Testing) for full guide.

## Troubleshooting Performance Issues

### High Latency

1. Check rule complexity: `SELECT * FROM rule_repository WHERE grl_code LIKE '%then%then%then%';`
2. Monitor webhook latency: `SELECT * FROM webhook_status_summary WHERE avg_latency_ms > 1000;`
3. Check data source cache: `SELECT * FROM datasource_cache_stats WHERE hit_rate_pct < 50;`
4. Analyze query plans: `EXPLAIN ANALYZE SELECT rule_execute_by_name(...);`

### High CPU Usage

1. Reduce rule complexity
2. Use connection pooling (pgBouncer)
3. Scale vertically (more vCPUs)
4. Cache results in Redis

### Memory Issues

1. Increase work_mem: `ALTER SYSTEM SET work_mem = '512MB';`
2. Clean old logs: `DELETE FROM webhook_logs WHERE called_at < NOW() - INTERVAL '7 days';`
3. Vacuum tables: `VACUUM FULL rule_executions;`
4. Monitor bloat: `SELECT * FROM pg_stat_user_tables;`

### Slow External API Calls

1. Increase cache TTL: `UPDATE rule_datasources SET cache_ttl_seconds = 600;`
2. Reduce timeout: `UPDATE rule_webhooks SET timeout_ms = 5000;`
3. Use async job queue for non-critical webhooks
4. Monitor external service health

## Production Checklist

- [ ] Repository functions created for all rules
- [ ] Appropriate indexes on rule_repository(rule_name)
- [ ] Connection pooling configured (pgBouncer/Pgpool)
- [ ] Monitoring enabled (execution logs, webhook stats)
- [ ] Auto-vacuum tuned for high-write tables
- [ ] Data source caching enabled (cache_ttl > 0)
- [ ] Webhook timeouts set appropriately
- [ ] Old logs cleaned up regularly (cron job)
- [ ] Performance baseline established (load tests)
- [ ] Alert thresholds configured (cache hit rate, latency)

## What's Next?

- **[Load Testing](Load-Testing)** - Run performance benchmarks
- **[Troubleshooting](Troubleshooting)** - Debug common issues
- **[Deployment](Deployment)** - Production deployment guide

---

**Previous**: [Load Testing](Load-Testing) | **Next**: [Troubleshooting](Troubleshooting) →
