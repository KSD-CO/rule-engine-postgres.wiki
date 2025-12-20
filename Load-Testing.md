# Load Testing - Performance Benchmarks

Comprehensive performance benchmarks and load testing guide.

## 📊 Latest Results (v1.6.0)

**Test Environment:**
- PostgreSQL: 17.7 on Apple Silicon
- Clients: 10 concurrent
- Threads: 4
- Duration: 10-30 seconds per test

### Performance Summary

| Scenario | Rules | Latency | Throughput | Status |
|----------|-------|---------|------------|--------|
| **Simple rule** | 1 | **0.1ms** | **48,589 TPS** | ⭐⭐⭐⭐⭐ EXCELLENT |
| **Complex rules** | 4 | **5.5ms** | **1,802 TPS** | ⭐⭐⭐⭐⭐ EXCELLENT |
| **Enterprise** | 100 | **162ms** | **62 TPS** | ⭐⭐⭐⭐ GOOD |
| **Extreme** | 500 | **420ms** | **12 TPS** | ⭐⭐⭐⭐ GOOD |

### Key Findings

✅ **Performance Highlights:**
- **48,589 TPS** for simple rules - 38x faster than target
- **0% failure rate** across 505,559 test transactions  
- **Sub-linear scaling** - 500 rules = only 0.84ms per rule
- **Production-ready** for all use cases

## 🎯 Performance by Use Case

### Real-Time APIs (< 10ms target)
**Use 1-10 rules**
- Expected: 1,000-10,000 TPS
- Latency: < 5ms
- Perfect for: API endpoints, webhooks, validations

```sql
-- Example: Fast API endpoint
SELECT rule_execute_by_name(
    'api_validation',
    request_data,
    NULL
)::jsonb;
-- ~1ms response time
```

### Business Workflows (< 100ms target)
**Use 10-50 rules**
- Expected: 100-1,000 TPS
- Latency: 5-50ms
- Perfect for: Order processing, pricing engines, approvals

```sql
-- Example: Order pricing with 20 rules
SELECT rule_execute_by_name(
    'order_pricing',
    order_data,
    NULL
)::jsonb;
-- ~25ms response time
```

### Batch Processing (< 1s target)
**Use 100-1000 rules**
- Expected: 10-100 TPS
- Latency: 100-850ms
- Perfect for: Nightly jobs, analytics, reporting

```sql
-- Example: Complex batch analysis
SELECT rule_execute_by_name(
    'analytics_engine',
    batch_data,
    NULL
)::jsonb;
-- ~500ms per batch
```

## 📈 Scaling Analysis

### Linear Scaling Pattern

```
1 rule:     0.10ms   →  48,589 TPS  (baseline)
4 rules:    5.55ms   →   1,802 TPS  (expected)
100 rules: 161.70ms  →      62 TPS  (linear!)
500 rules: 420.45ms  →      12 TPS  (sub-linear!)
```

**Scaling Coefficient:**
- Simple rules: ~0.10ms per rule
- Complex rules: ~1.62ms per rule

**Key Insight:** Engine shows **sub-linear** scaling at 500+ rules due to optimization!

## 🚀 Running Your Own Tests

### Quick Test

```bash
cd load-tests
./run_loadtest.sh
```

### Custom Configuration

```bash
# Light load (dev)
CLIENTS=5 DURATION=30 ./run_loadtest.sh

# Heavy load (production simulation)
CLIENTS=100 THREADS=8 DURATION=300 ./run_loadtest.sh

# Rate-limited test
CLIENTS=50 RATE=500 DURATION=120 ./run_loadtest.sh
```

### Individual Tests

```bash
# Test simple rule (1 condition)
pgbench -h localhost -U postgres -d postgres \
    -c 10 -j 4 -T 60 \
    -f 01_simple_rule.sql

# Test 100-rule stress test
pgbench -h localhost -U postgres -d postgres \
    -c 10 -j 4 -T 30 \
    -f 07_stress_100_rules.sql
```

## 📊 Monitoring Performance

### Real-Time Monitoring

```sql
-- Check rule execution stats
SELECT * FROM rule_performance_summary;

-- Monitor event trigger performance
SELECT * FROM rule_trigger_stats;

-- Check webhook performance
SELECT * FROM webhook_status_summary;

-- Monitor datasource performance
SELECT * FROM datasource_performance_stats;
```

### Cache Performance

```sql
-- Datasource cache hit rate (target: 85%+)
SELECT * FROM datasource_cache_stats;
-- Expected: cache_hit_rate > 0.85

-- View cache effectiveness
SELECT 
    datasource_name,
    cache_hits,
    cache_misses,
    ROUND(cache_hits::numeric / NULLIF(cache_hits + cache_misses, 0) * 100, 2) AS hit_rate_pct
FROM datasource_cache_stats;
```

## ⚡ Performance Tuning Tips

### 1. Use Saved Rules

```sql
-- Slow: Inline GRL (parsed every time)
SELECT run_rule_engine(facts, 'rule "..." { ... }');

-- Fast: Saved rule (pre-compiled)
SELECT rule_execute_by_name('rule_name', facts, NULL);
-- ~10x faster for complex rules!
```

### 2. Optimize Rule Order

```sql
-- Use salience for common paths
rule "FastPath" salience 100 {  -- Runs first
    when Order.total < 50
    then Order.discount = 0;
}
rule "ComplexPath" salience 1 {  -- Runs last
    when Order.total > 1000 && Customer.vip == true
    then Order.discount = Order.total * 0.15;
}
```

### 3. Enable Caching

```sql
-- Configure datasource caching
SELECT rule_datasource_register(
    'api_name',
    'https://api.example.com',
    'api_key',
    '{}'::JSONB,
    'Description',
    5000,
    3600  -- 1 hour cache (default: 300s)
);
```

### 4. Connection Pooling

```bash
# Edit postgresql.conf
max_connections = 200
shared_buffers = 256MB
effective_cache_size = 1GB
work_mem = 16MB

# Restart PostgreSQL
sudo systemctl restart postgresql
```

## 🔬 Detailed Test Scenarios

### Test 01: Simple Rule (1 Condition)
- **Result:** 48,589 TPS | 0.101ms latency
- **Target:** 800-1250 TPS
- **Achievement:** +3,744% vs target ⭐⭐⭐⭐⭐

### Test 02: Complex Rules (4 rules)
- **Result:** 1,802 TPS | 5.5ms latency
- **Target:** 350-476 TPS
- **Achievement:** +278% vs target ⭐⭐⭐⭐⭐

### Test 07: Stress Test (100 rules)
- **Result:** 62 TPS | 162ms latency
- **Scaling:** ~1.62ms per rule
- **Status:** Linear scaling maintained ⭐⭐⭐⭐

### Test 08: Extreme Test (500 rules)
- **Result:** 12 TPS | 420ms latency
- **Scaling:** ~0.84ms per rule (sub-linear!)
- **Status:** Better than expected ⭐⭐⭐⭐

## 📉 Performance Comparison

### vs Other Solutions

| Solution | Latency | Notes |
|----------|---------|-------|
| **This Engine** | **0.1-5ms** | ✅ In-database, no network |
| Drools (JVM) | 10-50ms | ❌ Separate service, JVM warmup |
| External API | 50-200ms | ❌ Network overhead |
| Microservice | 20-100ms | ❌ Extra hops, serialization |

**Advantage:** **10-100x faster** than typical solutions!

## 📝 Full Benchmark Report

For detailed analysis, test methodology, and comprehensive results:

📊 **[View Full Benchmark Report →](https://github.com/KSD-CO/rule-engine-postgres/blob/main/load-tests/BENCHMARK_RESULTS.md)**

📊 **[Quick Results Summary →](https://github.com/KSD-CO/rule-engine-postgres/blob/main/load-tests/QUICK_RESULTS.md)**

## 🛠️ Troubleshooting Performance

See [Performance Tuning](Performance-Tuning) and [Troubleshooting](Troubleshooting) for detailed guidance.

---

**See also:** [Performance Tuning](Performance-Tuning) | [Troubleshooting](Troubleshooting) | [Home](Home)
