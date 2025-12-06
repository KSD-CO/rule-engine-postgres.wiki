# Installation Guide

## Prerequisites

- PostgreSQL 16 or 17
- Ubuntu/Debian or macOS
- `sudo` access for installation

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
wget https://github.com/KSD-CO/rule-engine-postgres/releases/download/v1.1.0/postgresql-17-rule-engine_1.1.0_amd64.deb
sudo dpkg -i postgresql-17-rule-engine_1.1.0_amd64.deb
sudo apt-get install -f
```

**PostgreSQL 16:**
```bash
wget https://github.com/KSD-CO/rule-engine-postgres/releases/download/v1.1.0/postgresql-16-rule-engine_1.1.0_amd64.deb
sudo dpkg -i postgresql-16-rule-engine_1.1.0_amd64.deb
sudo apt-get install -f
```

### macOS

Build from source (see [Building from Source](Building-from-Source)).

## Enable Extension

After installation:

```sql
-- Connect to your database
psql -d your_database

-- Create extension
CREATE EXTENSION rule_engine_postgre_extensions;

-- Verify installation
SELECT extversion FROM pg_extension WHERE extname = 'rule_engine_postgre_extensions';
-- Should return: 1.1.0

-- Test with simple rule
SELECT run_rule_engine(
    '{"value": 10}',
    'rule "test" { when value > 5 then result = "OK"; }'
);
```

## Upgrading from v1.0.0

```sql
-- Upgrade extension
ALTER EXTENSION rule_engine_postgre_extensions UPDATE TO '1.1.0';

-- Verify upgrade
SELECT extversion FROM pg_extension WHERE extname = 'rule_engine_postgre_extensions';
```

The Rule Repository schema will be created automatically.

## Troubleshooting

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
sudo -u postgres psql -d your_database -c "CREATE EXTENSION rule_engine_postgre_extensions;"
```

### Version mismatch

```bash
# Reinstall package
sudo dpkg -r postgresql-17-rule-engine
sudo dpkg -i postgresql-17-rule-engine_1.1.0_amd64.deb
```

---

**Next**: [Quick Start](Quick-Start) →
