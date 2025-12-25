# Rule Engine PostgreSQL - Documentation Wiki

[![Version](https://img.shields.io/badge/version-1.7.0-blue.svg)](https://github.com/KSD-CO/rule-engine-postgres/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Performance](https://img.shields.io/badge/Performance-48.5k_TPS-brightgreen.svg)](https://github.com/KSD-CO/rule-engine-postgres/blob/main/load-tests/BENCHMARK_RESULTS.md)

Production-ready PostgreSQL extension for executing business rules with **24 built-in functions**, forward/backward chaining, complete rule versioning, webhooks, and external data sources.

> **🆕 What's New in v1.7.0:**
> - **24 Built-in Functions** for GRL rules (Date/Time, String, Math, JSON)
> - Intelligent preprocessing layer for function evaluation
> - SQL wrapper functions for ad-hoc queries
> - [Full Documentation →](Built-in-Functions)

## 📚 Documentation Structure

### Getting Started
- **[Installation Guide](Installation-Guide)** - Install on Ubuntu, Debian, or macOS
- **[Quick Start](Quick-Start)** - 5-minute tutorial
- **[Configuration](Configuration)** - Extension settings and tuning

### Core Concepts
- **[Forward Chaining](Forward-Chaining)** - Event-driven rule execution
- **[Backward Chaining](Backward-Chaining)** - Goal-driven reasoning with proof traces
- **[GRL Syntax](GRL-Syntax)** - Grule Rule Language reference

### Features
- **[Built-in Functions](Built-in-Functions)** - 24 utility functions for GRL (v1.7.0+) 🆕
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

## 📊 Current Version: 1.7.0

### What's New in 1.7.0 🆕
- 🎯 **24 Built-in Functions** - Date/Time, String, Math, and JSON utilities
- ⚡ **GRL Preprocessing** - Intelligent function evaluation before rule execution
- 🔧 **SQL Wrappers** - `rule_function_call()` and `rule_function_list()`
- ✅ **Zero Overhead** - Functions pre-evaluated with no runtime cost
- 📚 **Full Documentation** - Complete API reference and examples

### Previous Major Releases
- **v1.6.0** - External Data Sources with REST API integration
- **v1.5.0** - Webhook support with HTTP callouts and retry logic
- **v1.4.0** - Testing framework with assertions and validation
- **v1.3.0** - Rule sets and advanced templating
- **v1.2.0** - Event triggers for automatic rule execution
- **v1.1.0** - Rule repository with versioning and audit trail

### Underlying RETE Engine Updates
- **rust-rule-engine v1.14.0** - Alpha Memory Indexing (800-40,000x speedup for filtered queries)
- **rust-rule-engine v1.13.0** - Beta Memory Indexing (11-1,235x speedup for joins)

See [CHANGELOG](https://github.com/KSD-CO/rule-engine-postgres/blob/main/CHANGELOG.md) for full history.

## ⚡ Performance

**Latest Benchmark Results** (PostgreSQL 17.7 on Apple Silicon):

| Scenario | Rules | Latency | Throughput |
|----------|-------|---------|------------|
| Simple rule | 1 | **0.1ms** | **48,589 TPS** |
| Complex rules | 4 | **5.5ms** | **1,802 TPS** |
| Enterprise ruleset | 100 | **162ms** | **62 TPS** |
| Extreme batch | 500 | **420ms** | **12 TPS** |

**Key Findings:**
- ✅ **48,589 TPS** for simple rules - 38x faster than expected
- ✅ **Sub-linear scaling** - 500 rules = only 0.84ms per rule
- ✅ **0% failure rate** across 505,559 test transactions
- ✅ **Production-ready** for all use cases

📊 **[View Full Benchmark Report →](https://github.com/KSD-CO/rule-engine-postgres/blob/main/load-tests/BENCHMARK_RESULTS.md)**

## 💡 Example

```sql
-- IMPORTANT: Install pgcrypto first (required for v1.6.0+)
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE EXTENSION rule_engine_postgre_extensions;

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

-- Register external API (v1.6.0+)
SELECT rule_datasource_register(
    'fraud_api',
    'https://api.fraud-check.example.com',
    'api_key',
    '{"Content-Type": "application/json"}'::JSONB,
    'Fraud detection API',
    5000,
    300
);

-- Set encrypted credentials
SELECT rule_datasource_auth_set(1, 'api_key', 'your-secret-key');
-- ✅ Credential stored encrypted using pgcrypto

-- Fetch data (with caching)
SELECT rule_datasource_fetch(1, '/v1/score/customer123', '{}'::JSONB);
```

## 🆘 Need Help?

- Check [Troubleshooting](Troubleshooting) page
- Search [existing issues](https://github.com/KSD-CO/rule-engine-postgres/issues)
- Ask in [Discussions](https://github.com/KSD-CO/rule-engine-postgres/discussions)

---

**Last Updated**: December 19, 2025  
**Maintainer**: [Ton That Vu](https://github.com/ttvuhm)
