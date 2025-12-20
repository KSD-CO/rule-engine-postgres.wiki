# Installation Guide

## Prerequisites

- PostgreSQL 16, 17, or 18 (beta)
- Ubuntu/Debian or macOS
- `sudo` access for installation
- `pgcrypto` extension (v1.6.0+ requirement)

## Quick Install (Ubuntu/Debian)

```bash
# One-liner install
curl -fsSL https://raw.githubusercontent.com/KSD-CO/rule-engine-postgres/main/quick-install.sh | bash
```

This script will:
1. Detect your PostgreSQL version
2. Download pre-built .deb package
3. Install the extension
4. Restart PostgreSQL

## Manual Installation

### Ubuntu/Debian

**PostgreSQL 17:**
```bash
wget https://github.com/KSD-CO/rule-engine-postgres/releases/download/v1.6.0/postgresql-17-rule-engine_1.6.0_amd64.deb
sudo dpkg -i postgresql-17-rule-engine_1.6.0_amd64.deb
sudo apt-get install -f
```

**PostgreSQL 16:**
```bash
wget https://github.com/KSD-CO/rule-engine-postgres/releases/download/v1.6.0/postgresql-16-rule-engine_1.6.0_amd64.deb
sudo dpkg -i postgresql-16-rule-engine_1.6.0_amd64.deb
sudo apt-get install -f
```

### macOS

Build from source (see [Building from Source](Building-from-Source)).

## Enable Extension

**IMPORTANT:** Install `pgcrypto` first (required for v1.6.0+):

```sql
-- Connect to your database
psql -d your_database

-- Install pgcrypto (required for credential encryption)
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- Create extension
CREATE EXTENSION rule_engine_postgre_extensions;

-- Verify installation
SELECT rule_engine_version();
-- Should return: 1.6.0

-- Test with simple rule
SELECT run_rule_engine(
    'rule "test" { when value > 5 then result = "OK"; }',
    '{"value": 10}'
);
```

## Upgrading to v1.6.0

**IMPORTANT:** Install `pgcrypto` before upgrading:

```sql
-- Install pgcrypto (required for v1.6.0+)
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- Upgrade extension
ALTER EXTENSION rule_engine_postgre_extensions UPDATE TO '1.6.0';

-- Verify upgrade
SELECT rule_engine_version();
-- Should return: 1.6.0
```

New features in v1.6.0:
- External data sources with encrypted credentials
- Enhanced caching with LRU algorithm
- Connection pooling for HTTP requests
- Performance monitoring views

## Troubleshooting

### "nested CREATE EXTENSION is not supported"

**Cause:** Extension v1.6.0+ requires `pgcrypto` to be installed first.

**Solution:**
```sql
-- Drop extension if already installed
DROP EXTENSION IF EXISTS rule_engine_postgre_extensions CASCADE;

-- Install pgcrypto first
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- Now install rule engine
CREATE EXTENSION rule_engine_postgre_extensions;

-- Verify installation
SELECT rule_engine_version();
```

### Extension not found

```bash
# Verify files exist (PostgreSQL 17)
ls /usr/lib/postgresql/17/lib/rule_engine*
ls /usr/share/postgresql/17/extension/rule_engine*

# Restart PostgreSQL
sudo systemctl restart postgresql@17
```

### Permission denied

```sql
-- Run as postgres user
sudo -u postgres psql -d your_database -c "CREATE EXTENSION IF NOT EXISTS pgcrypto;"
sudo -u postgres psql -d your_database -c "CREATE EXTENSION rule_engine_postgre_extensions;"
```

### Version mismatch

```bash
# Reinstall package
sudo dpkg -r postgresql-17-rule-engine
sudo dpkg -i postgresql-17-rule-engine_1.6.0_amd64.deb
```

For more troubleshooting help, see [Troubleshooting](Troubleshooting).

---

**Next**: [Quick Start](Quick-Start) →
