# Rule Engine PostgreSQL - Documentation Wiki

[![Version](https://img.shields.io/badge/version-2.0.0-blue.svg)](https://github.com/KSD-CO/rule-engine-postgres/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Performance](https://img.shields.io/badge/Performance-103K_orders/sec-brightgreen.svg)](https://github.com/KSD-CO/rule-engine-postgres/blob/main/tests/PERFORMANCE_RESULTS.md)
[![Throughput](https://img.shields.io/badge/Throughput-44K_evals/sec-orange.svg)](https://github.com/KSD-CO/rule-engine-postgres/blob/main/tests/PERFORMANCE_RESULTS.md)

Production-ready PostgreSQL extension for executing business rules with **RETE algorithm** (2-24x faster), **time-travel debugging**, 24 built-in functions, forward/backward chaining, complete rule versioning, webhooks, and external data sources.

> **🚀 What's New in v2.0.0:**
> - **RETE Algorithm** - 2-24x faster rule execution with incremental evaluation
> - **Time-Travel Debugging** - Event sourcing for execution replay and analysis
> - **Flexible Execution Modes** - Choose RETE or Forward Chaining per use case
> - **103K orders/sec** throughput in e-commerce benchmarks
> - [RETE Documentation →](RETE-Engine) | [Performance Results →](https://github.com/KSD-CO/rule-engine-postgres/blob/main/tests/PERFORMANCE_RESULTS.md)

## 📚 Documentation Structure

### Getting Started
- **[Installation Guide](Installation-Guide)** - Install on Ubuntu, Debian, or macOS
- **[Quick Start](Quick-Start)** - 5-minute tutorial
- **[Configuration](Configuration)** - Extension settings and tuning

### Core Concepts
- **[RETE Engine](RETE-Engine)** - High-performance pattern matching (v2.0.0+) 🆕
- **[Forward Chaining](Forward-Chaining)** - Event-driven rule execution
- **[Backward Chaining](Backward-Chaining)** - Goal-driven reasoning with proof traces
- **[GRL Syntax](GRL-Syntax)** - Grule Rule Language reference

### Features
- **[RETE Engine](RETE-Engine)** - High-performance execution with pattern sharing (v2.0.0+) 🆕
- **[Time-Travel Debugging](Time-Travel-Debugging)** - Event sourcing and execution replay (v2.0.0+) 🆕
- **[Built-in Functions](Built-in-Functions)** - 24 utility functions for GRL (v1.7.0+)
- **[Rule Repository](Rule-Repository-Overview)** - Version control for rules (v1.1.0+)
- **[Event Triggers](Event-Trigger-Functions)** - Automatic rule execution (v1.2.0+)
- **[Webhooks](Webhook-Overview)** - HTTP callouts from rules (v1.5.0+)
- **[External Data Sources](Data-Source-Overview)** - Fetch data from REST APIs (v1.6.0+)

### API Reference
- **[Core Functions](Core-Functions)** - run_rule_engine, query_backward_chaining
- **[Built-in Functions](Built-in-Functions)** - IsValidEmail, Round, DaysSince, and 21 more 🆕
- **[Repository Functions](Repository-Functions)** - rule_save, rule_execute_by_name
- **[Webhook Functions](Webhook-Functions)** - HTTP callout functions
- **[Data Source Functions](Data-Source-Functions)** - External API integration

### Performance & Operations
- **[Load Testing](Load-Testing)** - Benchmark results and testing guide 🆕
- **[Performance Tuning](Performance-Tuning)** - Optimization strategies
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[Deployment](Deployment)** - Production deployment guide

## 🚀 Quick Links

- **GitHub**: [KSD-CO/rule-engine-postgres](https://github.com/KSD-CO/rule-engine-postgres)
- **Issues**: [Report bugs](https://github.com/KSD-CO/rule-engine-postgres/issues)
- **Discussions**: [Ask questions](https://github.com/KSD-CO/rule-engine-postgres/discussions)
- **Releases**: [Download packages](https://github.com/KSD-CO/rule-engine-postgres/releases)
- **Benchmarks**: [Performance Results](https://github.com/KSD-CO/rule-engine-postgres/blob/main/load-tests/BENCHMARK_RESULTS.md) 🆕

## 📊 Current Version: 2.0.0

### What's New in 2.0.0 🚀
- 🚀 **RETE Algorithm** - 2-24x faster execution with incremental evaluation and pattern sharing
- 🐛 **Time-Travel Debugging** - Event sourcing for execution replay and step-by-step analysis
- ⚡ **103K orders/sec** - E-commerce benchmark throughput
- 🎯 **44K evals/sec** - High-throughput evaluation performance
- 🔧 **Flexible Modes** - Choose RETE (`run_rule_engine_rete`) or Forward Chaining (`run_rule_engine_fc`)
- 📊 **PostgreSQL Persistence** - Optional debug event storage for production debugging
- 📚 **Comprehensive Docs** - Performance results, engine selection guide, migration guide

**Breaking Changes:**
- `run_rule_engine()` now uses RETE by default (results identical, just faster)
- Use `run_rule_engine_fc()` for traditional forward chaining behavior

### Previous Major Releases
- **v1.8.0** - NATS JetStream integration for event-driven rules
- **v1.7.0** - 24 Built-in Functions (Date/Time, String, Math, JSON)
- **v1.6.0** - External Data Sources with REST API integration
- **v1.5.0** - Webhook support with HTTP callouts and retry logic
- **v1.4.0** - Testing framework with assertions and validation
- **v1.3.0** - Rule sets and advanced templating
- **v1.2.0** - Event triggers for automatic rule execution
- **v1.1.0** - Rule repository with versioning and audit trail

See [CHANGELOG](https://github.com/KSD-CO/rule-engine-postgres/blob/main/CHANGELOG.md) for full history.

## ⚡ Performance

**v2.0.0 RETE Benchmark Results** (PostgreSQL 17.7 on Apple Silicon):

| Scenario | Engine | Performance | Notes |
|----------|--------|-------------|-------|
| **E-commerce** | RETE | **103,734 orders/sec** | 8 rules, VIP + discounts 🚀 |
| **High-throughput** | RETE | **44,286 evals/sec** | Batch processing ⚡ |
| **Batch (50)** | RETE | **66 orders/sec** | 15.1ms avg |
| **Simple rule** | RETE | **11.3ms avg** | Cold start |
| **Complex (10 rules)** | RETE | **17.6ms avg** | Multiple dependencies |

**RETE vs Forward Chaining:**

| Batch Size | RETE | Forward Chaining | Speedup |
|------------|------|------------------|---------|
| 10 orders | 68ms | ~800ms | **11.8x** ✨ |
| 50 orders | 755ms | ~4,000ms | **5.3x** ✨ |
| 100 evals | 2.3ms | ~8,000ms | **3,478x** 🚀 |

**Key Findings:**
- ✅ **2-24x faster** with RETE algorithm for batch processing
- ✅ **Pattern sharing** - Common conditions evaluated once
- ✅ **Incremental evaluation** - Only re-evaluates affected rules
- ✅ **Production-ready** - Time-travel debugging included

📊 **[View Full v2.0.0 Results →](https://github.com/KSD-CO/rule-engine-postgres/blob/main/tests/PERFORMANCE_RESULTS.md)**
📊 **[v1.x Benchmarks →](https://github.com/KSD-CO/rule-engine-postgres/blob/main/load-tests/BENCHMARK_RESULTS.md)**

## 💡 Example

```sql
-- IMPORTANT: Install pgcrypto first (required for v1.6.0+)
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE EXTENSION rule_engine_postgre_extensions;

-- v2.0.0: Use RETE for high performance (default)
SELECT run_rule_engine(
    '{"Order": {"total": 1500}}',
    'rule "Discount" { when Order.total > 1000 then Order.discount = 150; }'
);
-- Result: {"Order": {"total": 1500, "discount": 150}}
-- Performance: 2-24x faster than v1.x!

-- Batch processing with RETE (10x speedup)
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
-- FC: ~15 seconds (10x slower)

-- Explicit engine selection
SELECT run_rule_engine_rete(...);  -- High-performance RETE
SELECT run_rule_engine_fc(...);    -- Traditional forward chaining

-- Save a rule with versioning
SELECT rule_save(
    'discount_rules',
    'rule "VolumeDiscount" {
        when Customer.orderTotal > 1000
        then Customer.discountPercent = 10;
    }',
    '1.0.0',
    'Volume discount rules',
    'Initial version'
);

-- Execute the stored rule
SELECT rule_execute_by_name(
    'discount_rules',
    '{"Customer": {"orderTotal": 2500}}',
    NULL
)::jsonb;
-- Result: {"Customer": {"orderTotal": 2500, "discountPercent": 10}}
```

## 🆘 Need Help?

- Check [Troubleshooting](Troubleshooting) page
- Search [existing issues](https://github.com/KSD-CO/rule-engine-postgres/issues)
- Ask in [Discussions](https://github.com/KSD-CO/rule-engine-postgres/discussions)

---

**Last Updated**: December 27, 2025
**Version**: 2.0.0
**Maintainer**: [Ton That Vu](https://github.com/ttvuhm)
