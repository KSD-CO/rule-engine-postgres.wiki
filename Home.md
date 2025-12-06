# Rule Engine PostgreSQL - Documentation Wiki

[![Version](https://img.shields.io/badge/version-1.1.0-blue.svg)](https://github.com/KSD-CO/rule-engine-postgres/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Production-ready PostgreSQL extension for executing business rules with forward/backward chaining and complete rule versioning.

## 📚 Documentation Structure

### Getting Started
- **[Installation Guide](Installation-Guide)** - Install on Ubuntu, Debian, or macOS
- **[Quick Start](Quick-Start)** - 5-minute tutorial
- **[Configuration](Configuration)** - Extension settings and tuning

### Core Concepts
- **[Forward Chaining](Forward-Chaining)** - Event-driven rule execution
- **[Backward Chaining](Backward-Chaining)** - Goal-driven reasoning with proof traces
- **[GRL Syntax](GRL-Syntax)** - Grule Rule Language reference

### Rule Repository (v1.1.0+)
- **[Rule Repository Overview](Rule-Repository-Overview)** - Version control for rules
- **[Rule Versioning](Rule-Versioning)** - Semantic versioning and activation
- **[Rule Tagging](Rule-Tagging)** - Organization with tags (env, feature flags)
- **[Audit Trail](Audit-Trail)** - Complete change history

### API Reference
- **[Core Functions](Core-Functions)** - run_rule_engine, query_backward_chaining
- **[Repository Functions](Repository-Functions)** - rule_save, rule_execute_by_name, etc.
- **[Health & Monitoring](Health-and-Monitoring)** - Health checks, error codes

### Use Cases & Examples
- **[E-Commerce](Use-Case-ECommerce)** - Dynamic pricing, discounts
- **[Banking](Use-Case-Banking)** - Loan approval, credit scoring
- **[Healthcare](Use-Case-Healthcare)** - Patient risk assessment
- **[SaaS Billing](Use-Case-SaaS)** - Usage-based pricing tiers

### Advanced Topics
- **[Performance Tuning](Performance-Tuning)** - Optimization strategies
- **[Multi-Environment Deployment](Multi-Environment-Deployment)** - Dev/Staging/Prod
- **[A/B Testing](AB-Testing)** - Version comparison strategies
- **[Integration Patterns](Integration-Patterns)** - Application integration

### Operations
- **[Deployment](Deployment)** - Production deployment guide
- **[Backup & Recovery](Backup-Recovery)** - Rule repository backup strategies
- **[Monitoring](Monitoring)** - Metrics and observability
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

### Development
- **[Building from Source](Building-from-Source)** - Compile extension
- **[Contributing](Contributing)** - Development guidelines
- **[Release Process](Release-Process)** - For maintainers

## 🚀 Quick Links

- **GitHub**: [KSD-CO/rule-engine-postgres](https://github.com/KSD-CO/rule-engine-postgres)
- **Issues**: [Report bugs](https://github.com/KSD-CO/rule-engine-postgres/issues)
- **Discussions**: [Ask questions](https://github.com/KSD-CO/rule-engine-postgres/discussions)
- **Releases**: [Download packages](https://github.com/KSD-CO/rule-engine-postgres/releases)

## 📊 Current Version: 1.1.0

### What's New
- ✅ **Rule Repository** - Store, version, and manage rules in database
- ✅ **Backward Chaining with Stored Rules** - Goal queries on versioned rules
- ✅ **Complete Audit Trail** - Track all rule changes
- ✅ **Tag-based Organization** - Environment tags, feature flags
- ✅ **PostgreSQL 16 & 17 Support**

See [CHANGELOG](https://github.com/KSD-CO/rule-engine-postgres/blob/main/CHANGELOG.md) for full history.

## 💡 Example

```sql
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
);

-- Query with backward chaining
SELECT rule_can_prove_by_name(
    'eligibility_rules',
    '{"User": {"Age": 25}}',
    'User.CanVote == true',
    NULL
);
-- Returns: true
```

## 🆘 Need Help?

- Check [Troubleshooting](Troubleshooting) page
- Search [existing issues](https://github.com/KSD-CO/rule-engine-postgres/issues)
- Ask in [Discussions](https://github.com/KSD-CO/rule-engine-postgres/discussions)
- Read [FAQ](FAQ)

---

**Last Updated**: December 6, 2025  
**Maintainer**: [Ton That Vu](https://github.com/ttvuhm)
