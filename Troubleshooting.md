# Troubleshooting

Common issues and solutions for rule-engine-postgres.

## Installation Issues

### "nested CREATE EXTENSION is not supported"

**Error:**
```
ERROR:  nested CREATE EXTENSION is not supported
HINT:  Install the required extension pgcrypto before installing rule_engine_postgre_extensions
```

**Cause:** Extension v1.6.0+ requires `pgcrypto` to be installed first for credential encryption.

**Solution:**
```sql
-- Drop the partially installed extension
DROP EXTENSION IF NOT EXISTS rule_engine_postgre_extensions CASCADE;

-- Install pgcrypto first
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- Now install rule engine
CREATE EXTENSION rule_engine_postgre_extensions;

-- Verify
SELECT rule_engine_version();
```

### "extension not found"

**Error:**
```
ERROR:  could not open extension control file "...rule_engine_postgre_extensions.control"
```

**Solution:**
```bash
# Ubuntu/Debian
sudo apt-get install postgresql-16-rule-engine

# Or quick install
curl -fsSL https://raw.githubusercontent.com/KSD-CO/rule-engine-postgres/main/quick-install.sh | bash

# Restart PostgreSQL
sudo systemctl restart postgresql
```

### Permission Denied

**Error:**
```
ERROR:  permission denied for extension rule_engine_postgre_extensions
```

**Solution:**
```bash
# Fix file permissions
sudo chmod 755 /usr/lib/postgresql/16/lib/rule_engine_postgre_extensions.so
sudo chmod 644 /usr/share/postgresql/16/extension/rule_engine_postgre_extensions.control

# Restart PostgreSQL
sudo systemctl restart postgresql
```

## Runtime Issues

### Invalid JSON in Facts

**Error:**
```
ERROR:  Invalid JSON in facts parameter
```

**Solution:**
```sql
-- Validate JSON before using
SELECT '{"Order": {"total": 100}}'::jsonb;

-- Use proper quoting
SELECT run_rule_engine(
    '{"Order": {"total": 100, "discount": 0}}',  -- Valid JSON
    'rule "Test" { when Order.total > 50 then Order.discount = 10; }'
);
```

### Rule Already Exists

**Error:**
```
ERROR:  Rule version 1.0.0 already exists for rule_name
```

**Solution:**
```sql
-- Option 1: Use NULL for auto-increment
SELECT rule_save('my_rule', '...', NULL, 'Description', 'Notes');

-- Option 2: Use different version
SELECT rule_save('my_rule', '...', '1.1.0', 'Description', 'Notes');

-- Option 3: Delete old version first
SELECT rule_delete('my_rule', '1.0.0');
```

### Cannot Delete Active Version

**Error:**
```
ERROR:  Cannot delete active version
```

**Solution:**
```sql
-- Activate a different version first
SELECT rule_activate('my_rule', '2.0.0');

-- Now delete old version
SELECT rule_delete('my_rule', '1.0.0');
```

## Performance Issues

### Slow Rule Execution

**Symptoms:** Rules taking > 100ms

**Solutions:**
1. Use saved rules instead of inline GRL
```sql
-- Slow: inline GRL
SELECT run_rule_engine(facts, 'rule "..." { ... }');

-- Fast: saved rule
SELECT rule_execute_by_name('rule_name', facts, NULL);
```

2. Optimize rule conditions
```sql
-- Slow: multiple OR conditions
when Order.status == "A" || Order.status == "B" || Order.status == "C"

-- Fast: use IN-style check (if supported)
when Order.status IN ["A", "B", "C"]
```

3. Use salience to control execution order
```sql
rule "HighPriority" salience 100 { ... }
rule "LowPriority" salience 1 { ... }
```

### High Memory Usage

**Solution:**
```sql
-- Limit fact object size
-- Keep facts < 10KB for best performance

-- Use connection pooling
-- Set max_connections appropriately in postgresql.conf
```

## External Data Source Issues

### Datasource Timeout

**Error:**
```
ERROR:  Datasource request timeout after 5000ms
```

**Solution:**
```sql
-- Increase timeout
SELECT rule_datasource_register(
    'slow_api',
    'https://api.example.com',
    'none',
    '{}'::JSONB,
    'Slow API',
    30000,  -- 30 second timeout
    300
);
```

### Authentication Failed

**Error:**
```
ERROR:  Authentication failed: 401 Unauthorized
```

**Solution:**
```sql
-- Verify credentials are set
SELECT * FROM datasource_encryption_audit WHERE datasource_id = 1;

-- Re-set credentials
SELECT rule_datasource_auth_set(1, 'api_key', 'correct-key-here');
```

### Low Cache Hit Rate

**Symptoms:** Cache hit rate < 50%

**Solution:**
```sql
-- Increase cache TTL
SELECT rule_datasource_register(
    'api_name',
    'https://api.example.com',
    'api_key',
    '{}'::JSONB,
    'Description',
    5000,
    3600  -- 1 hour cache instead of 5 minutes
);

-- Check cache stats
SELECT * FROM datasource_cache_stats;
```

## Webhook Issues

### Webhook Timeout

**Error:**
```
ERROR:  Webhook timeout after 10000ms
```

**Solution:**
```sql
-- Increase timeout
SELECT rule_webhook_register(
    'slow_webhook',
    'https://hooks.example.com/slow',
    'POST',
    '{}'::JSONB,
    'Slow webhook',
    30000,  -- 30 seconds
    3
);
```

### Too Many Retries

**Symptoms:** Webhook stuck retrying

**Solution:**
```sql
-- Check webhook status
SELECT * FROM webhook_status_summary;

-- Disable retries if needed
UPDATE rule_webhooks 
SET retry_enabled = false 
WHERE webhook_name = 'problematic_webhook';
```

## Database Issues

### Connection Pool Exhausted

**Error:**
```
FATAL:  sorry, too many clients already
```

**Solution:**
```bash
# Edit postgresql.conf
max_connections = 200

# Restart PostgreSQL
sudo systemctl restart postgresql
```

### Lock Timeout

**Error:**
```
ERROR:  canceling statement due to lock timeout
```

**Solution:**
```sql
-- Increase lock timeout
SET lock_timeout = '10s';

-- Or in postgresql.conf
lock_timeout = 10000
```

## Debug Mode

Enable detailed logging:

```sql
-- Check current log level
SHOW log_min_messages;

-- Enable debug logging
SET log_min_messages = 'DEBUG1';

-- Run your query
SELECT rule_execute_by_name(...);

-- Check PostgreSQL logs
```

```bash
# View PostgreSQL logs
sudo tail -f /var/log/postgresql/postgresql-16-main.log
```

## Getting Help

If your issue isn't listed here:

1. **Check PostgreSQL logs**
   ```bash
   sudo tail -100 /var/log/postgresql/postgresql-16-main.log
   ```

2. **Enable debug mode and reproduce**
   ```sql
   SET client_min_messages TO DEBUG1;
   -- Run problematic query
   ```

3. **Search existing issues**
   - [GitHub Issues](https://github.com/KSD-CO/rule-engine-postgres/issues)

4. **Ask for help**
   - [GitHub Discussions](https://github.com/KSD-CO/rule-engine-postgres/discussions)
   - Include: PostgreSQL version, extension version, error message, minimal reproduction

5. **Report a bug**
   - [Create an issue](https://github.com/KSD-CO/rule-engine-postgres/issues/new)

---

**See also:** [Installation Guide](Installation-Guide) | [Performance Tuning](Performance-Tuning) | [Home](Home)
