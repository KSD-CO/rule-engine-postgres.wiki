# Configuration

Configure rule-engine-postgres extension settings and limits.

## Extension Settings

### Input Validation Limits

Control maximum sizes for input data:

```sql
-- Maximum JSON input size (default: 1 MB)
ALTER SYSTEM SET rule_engine.max_json_size = '1048576';

-- Maximum GRL code size (default: 1 MB)
ALTER SYSTEM SET rule_engine.max_grl_size = '1048576';

-- Apply changes
SELECT pg_reload_conf();
```

**Note:** These settings are enforced at the PostgreSQL configuration level. Current version uses hard-coded defaults. Custom limits will be configurable in future releases.

### Execution Limits

```sql
-- Maximum rule execution time (default: 30 seconds)
-- Implemented via statement_timeout
SET statement_timeout = '30s';

-- For specific session
BEGIN;
SET LOCAL statement_timeout = '10s';
SELECT rule_execute_by_name('complex_rules', '{}', NULL);
COMMIT;
```

## Database Configuration

### Memory Settings

Optimize PostgreSQL for rule engine workloads:

```sql
-- Work memory for complex rules (default: 4MB)
ALTER SYSTEM SET work_mem = '256MB';

-- Shared buffers for caching (default: 128MB)
ALTER SYSTEM SET shared_buffers = '4GB';

-- Effective cache size (default: 4GB)
ALTER SYSTEM SET effective_cache_size = '16GB';

-- Reload configuration
SELECT pg_reload_conf();

-- Restart required for shared_buffers
-- sudo systemctl restart postgresql@17
```

### Connection Settings

```sql
-- Maximum connections (default: 100)
ALTER SYSTEM SET max_connections = 200;

-- Connection pooling recommended for high-traffic
-- Use pgBouncer or Pgpool-II
```

### Vacuum and Maintenance

```sql
-- Auto-vacuum settings for high-write tables
ALTER TABLE rule_executions SET (
    autovacuum_vacuum_scale_factor = 0.1,
    autovacuum_analyze_scale_factor = 0.05
);

ALTER TABLE webhook_logs SET (
    autovacuum_vacuum_scale_factor = 0.1,
    autovacuum_analyze_scale_factor = 0.05
);

ALTER TABLE datasource_cache SET (
    autovacuum_vacuum_scale_factor = 0.2,
    autovacuum_analyze_scale_factor = 0.1
);

-- Enable auto-vacuum
ALTER SYSTEM SET autovacuum = on;
ALTER SYSTEM SET autovacuum_max_workers = 4;
SELECT pg_reload_conf();
```

## External Data Source Configuration

### Connection Pooling

Connection pool settings (managed internally by reqwest HTTP client):

- **Idle connections per host:** 10 (default)
- **Connection timeout:** 30 seconds (default)
- **Keep-alive:** 90 seconds (default)

**Note:** Connection pooling is automatic. Custom pool sizes will be configurable in future releases.

### Cache Settings

Configure per-datasource caching:

```sql
-- Update cache TTL for specific datasource
UPDATE rule_datasources
SET cache_ttl_seconds = 600  -- 10 minutes
WHERE datasource_name = 'fraud_api';

-- Disable caching (set to 0)
UPDATE rule_datasources
SET cache_ttl_seconds = 0
WHERE datasource_name = 'realtime_api';

-- View current cache settings
SELECT
    datasource_name,
    cache_ttl_seconds,
    timeout_ms
FROM rule_datasources;
```

### Timeout Configuration

```sql
-- Update timeout for slow API
UPDATE rule_datasources
SET timeout_ms = 60000  -- 60 seconds
WHERE datasource_name = 'ml_prediction';

-- Fast timeout for quick APIs
UPDATE rule_datasources
SET timeout_ms = 2000  -- 2 seconds
WHERE datasource_name = 'cache_check';
```

### Retry Configuration

```sql
-- Update max retries
UPDATE rule_datasources
SET max_retries = 5
WHERE datasource_name = 'unreliable_api';

-- Disable retries
UPDATE rule_datasources
SET max_retries = 0
WHERE datasource_name = 'critical_api';  -- Fail fast
```

## Webhook Configuration

### Timeout and Retry

```sql
-- Update webhook timeout
UPDATE rule_webhooks
SET timeout_ms = 15000  -- 15 seconds
WHERE webhook_name = 'slow_endpoint';

-- Update max retries
UPDATE rule_webhooks
SET max_retries = 5
WHERE webhook_name = 'important_notification';

-- View current settings
SELECT
    webhook_name,
    timeout_ms,
    max_retries
FROM rule_webhooks;
```

### Headers Management

```sql
-- Update authentication headers
UPDATE rule_webhooks
SET headers = '{"Authorization": "Bearer new-token-here"}'::JSONB
WHERE webhook_name = 'api_endpoint';

-- Add custom headers
UPDATE rule_webhooks
SET headers = headers || '{"X-Custom-Header": "value"}'::JSONB
WHERE webhook_name = 'custom_api';
```

## Logging Configuration

### Enable Query Logging

```sql
-- Log all rule executions (for debugging)
ALTER SYSTEM SET log_statement = 'all';
ALTER SYSTEM SET log_min_duration_statement = 0;  -- Log all queries
SELECT pg_reload_conf();

-- Production: Log only slow queries
ALTER SYSTEM SET log_statement = 'none';
ALTER SYSTEM SET log_min_duration_statement = 1000;  -- Log queries > 1s
SELECT pg_reload_conf();
```

### Rule Execution Logs

Control logging via `rule_executions` table:

```sql
-- Enable execution logging (default: enabled)
CREATE OR REPLACE FUNCTION log_rule_execution()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO rule_executions (
        rule_name,
        input_json,
        output_json,
        executed_at
    ) VALUES (
        NEW.rule_name,
        NEW.input_json,
        NEW.output_json,
        NOW()
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Clean old execution logs
DELETE FROM rule_executions
WHERE executed_at < NOW() - INTERVAL '30 days';
```

### Webhook Logs Retention

```sql
-- Automatically clean old webhook logs (cron job)
CREATE EXTENSION IF NOT EXISTS pg_cron;

SELECT cron.schedule(
    'clean-webhook-logs',
    '0 2 * * *',  -- 2 AM daily
    $$DELETE FROM webhook_logs WHERE called_at < NOW() - INTERVAL '7 days'$$
);

-- Manual cleanup
DELETE FROM webhook_logs
WHERE called_at < NOW() - INTERVAL '7 days';
```

### Data Source Cache Cleanup

```sql
-- Auto-cleanup expired cache entries
CREATE OR REPLACE FUNCTION cleanup_datasource_cache()
RETURNS void AS $$
BEGIN
    DELETE FROM datasource_cache
    WHERE cached_at + (ttl_seconds || ' seconds')::INTERVAL < NOW();
END;
$$ LANGUAGE plpgsql;

-- Schedule daily cleanup
SELECT cron.schedule(
    'clean-datasource-cache',
    '0 3 * * *',  -- 3 AM daily
    $$SELECT cleanup_datasource_cache()$$
);
```

## Security Configuration

### pgcrypto Settings

Credential encryption uses pgcrypto's AES-256:

```sql
-- Verify pgcrypto is installed
SELECT * FROM pg_extension WHERE extname = 'pgcrypto';

-- Encryption is automatic when using:
SELECT rule_datasource_auth_set(
    datasource_id,
    auth_type,
    'your-secret-credential'  -- Encrypted automatically
);
```

**Security Notes:**
- Credentials encrypted with AES-256-CBC
- Encryption key stored in PostgreSQL (managed by pgcrypto)
- For maximum security, use external secret management (Vault, AWS Secrets Manager)

### Connection Security

```sql
-- Require SSL for PostgreSQL connections
ALTER SYSTEM SET ssl = on;
ALTER SYSTEM SET ssl_cert_file = '/path/to/server.crt';
ALTER SYSTEM SET ssl_key_file = '/path/to/server.key';
SELECT pg_reload_conf();
-- Restart required
```

### Row-Level Security (RLS)

Restrict access to rules by user:

```sql
-- Enable RLS on rule_repository
ALTER TABLE rule_repository ENABLE ROW LEVEL SECURITY;

-- Policy: Users can only access their own rules
CREATE POLICY user_rules ON rule_repository
    USING (created_by = current_user);

-- Grant read access to specific user
GRANT SELECT ON rule_repository TO app_user;

-- Test RLS
SET ROLE app_user;
SELECT * FROM rule_repository;  -- Only sees own rules
RESET ROLE;
```

## Performance Configuration

### Connection Pooling (pgBouncer)

**pgbouncer.ini:**
```ini
[databases]
mydb = host=localhost port=5432 dbname=mydb

[pgbouncer]
pool_mode = transaction
max_client_conn = 1000
default_pool_size = 25
min_pool_size = 5
reserve_pool_size = 5
reserve_pool_timeout = 3
max_db_connections = 100
max_user_connections = 100

# Server settings
server_idle_timeout = 600
server_lifetime = 3600
server_connect_timeout = 15

# Client settings
query_timeout = 30
client_idle_timeout = 300
```

### Shared Preload Libraries

For performance-critical deployments:

```sql
-- Add to postgresql.conf
ALTER SYSTEM SET shared_preload_libraries = 'pg_stat_statements';

-- Restart required
-- sudo systemctl restart postgresql@17

-- Enable pg_stat_statements
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- Monitor rule performance
SELECT
    query,
    calls,
    mean_exec_time,
    max_exec_time
FROM pg_stat_statements
WHERE query LIKE '%rule_execute%'
ORDER BY mean_exec_time DESC
LIMIT 10;
```

## Monitoring Configuration

### Enable Statistics

```sql
-- Track counts and timing
ALTER SYSTEM SET track_counts = on;
ALTER SYSTEM SET track_activities = on;
ALTER SYSTEM SET track_io_timing = on;
SELECT pg_reload_conf();

-- View table statistics
SELECT * FROM pg_stat_user_tables
WHERE schemaname = 'public'
  AND relname IN ('rule_repository', 'rule_executions', 'webhook_logs', 'datasource_cache');
```

### Custom Metrics Views

```sql
-- Create monitoring view
CREATE OR REPLACE VIEW rule_engine_metrics AS
SELECT
    'rules_total' AS metric,
    COUNT(*)::TEXT AS value
FROM rule_repository
UNION ALL
SELECT
    'executions_last_hour',
    COUNT(*)::TEXT
FROM rule_executions
WHERE executed_at > NOW() - INTERVAL '1 hour'
UNION ALL
SELECT
    'webhooks_total',
    COUNT(*)::TEXT
FROM rule_webhooks
UNION ALL
SELECT
    'datasources_total',
    COUNT(*)::TEXT
FROM rule_datasources
UNION ALL
SELECT
    'cache_hit_rate',
    ROUND(AVG(cache_hits::NUMERIC / NULLIF(total_requests, 0)), 3)::TEXT
FROM datasource_cache_stats;

-- Query metrics
SELECT * FROM rule_engine_metrics;
```

## Environment-Specific Configuration

### Development

```sql
-- Relaxed limits for testing
ALTER SYSTEM SET statement_timeout = 0;  -- No timeout
ALTER SYSTEM SET work_mem = '512MB';
ALTER SYSTEM SET shared_buffers = '2GB';
ALTER SYSTEM SET log_statement = 'all';  -- Verbose logging
SELECT pg_reload_conf();
```

### Staging

```sql
-- Production-like settings
ALTER SYSTEM SET statement_timeout = '30s';
ALTER SYSTEM SET work_mem = '256MB';
ALTER SYSTEM SET shared_buffers = '4GB';
ALTER SYSTEM SET log_min_duration_statement = 1000;  -- Log slow queries
SELECT pg_reload_conf();
```

### Production

```sql
-- Optimized for performance and security
ALTER SYSTEM SET statement_timeout = '10s';  -- Fail fast
ALTER SYSTEM SET work_mem = '256MB';
ALTER SYSTEM SET shared_buffers = '8GB';
ALTER SYSTEM SET effective_cache_size = '32GB';
ALTER SYSTEM SET log_min_duration_statement = 5000;  -- Log very slow queries only
ALTER SYSTEM SET ssl = on;  -- Require SSL
SELECT pg_reload_conf();
-- Restart required for shared_buffers
```

## Configuration Checklist

### Initial Setup
- [ ] PostgreSQL 16/17/18 installed
- [ ] pgcrypto extension installed
- [ ] rule_engine_postgre_extensions installed
- [ ] Basic memory settings configured (work_mem, shared_buffers)

### Production Deployment
- [ ] Connection pooling configured (pgBouncer/Pgpool)
- [ ] SSL enabled for connections
- [ ] Auto-vacuum tuned for high-write tables
- [ ] Statement timeout set appropriately
- [ ] Logging configured (log_min_duration_statement)
- [ ] pg_stat_statements enabled for monitoring
- [ ] Regular cleanup jobs scheduled (cron)
- [ ] Row-level security enabled (if multi-tenant)
- [ ] Backup strategy implemented

### Performance Optimization
- [ ] Data source caching enabled (cache_ttl > 0)
- [ ] Webhook timeouts configured per endpoint
- [ ] Connection pooling verified (check pool size)
- [ ] Query performance monitored (pg_stat_statements)
- [ ] Table statistics up to date (VACUUM ANALYZE)
- [ ] Indexes created on frequently queried columns

## Configuration Examples

### High-Throughput API Backend

```sql
-- Optimized for 10,000+ TPS
ALTER SYSTEM SET max_connections = 500;
ALTER SYSTEM SET shared_buffers = '16GB';
ALTER SYSTEM SET work_mem = '128MB';
ALTER SYSTEM SET effective_cache_size = '64GB';
ALTER SYSTEM SET statement_timeout = '5s';
ALTER SYSTEM SET log_min_duration_statement = 10000;  -- Log only very slow queries
SELECT pg_reload_conf();

-- Use pgBouncer with transaction pooling
-- pool_mode = transaction
-- default_pool_size = 50
```

### Batch Processing

```sql
-- Optimized for large batch operations
ALTER SYSTEM SET max_connections = 50;
ALTER SYSTEM SET shared_buffers = '8GB';
ALTER SYSTEM SET work_mem = '1GB';  -- Large work_mem for sorting
ALTER SYSTEM SET maintenance_work_mem = '2GB';
ALTER SYSTEM SET statement_timeout = '300s';  -- 5 minutes
ALTER SYSTEM SET log_min_duration_statement = 30000;
SELECT pg_reload_conf();
```

### Real-Time Analytics

```sql
-- Optimized for complex queries with external data sources
ALTER SYSTEM SET shared_buffers = '12GB';
ALTER SYSTEM SET work_mem = '512MB';
ALTER SYSTEM SET effective_cache_size = '48GB';
ALTER SYSTEM SET random_page_cost = 1.1;  -- SSD storage
ALTER SYSTEM SET statement_timeout = '15s';
SELECT pg_reload_conf();

-- Enable aggressive caching
UPDATE rule_datasources SET cache_ttl_seconds = 600;  -- 10 min cache
```

## Troubleshooting Configuration Issues

### Out of Memory Errors

```sql
-- Reduce work_mem
ALTER SYSTEM SET work_mem = '64MB';
SELECT pg_reload_conf();

-- Check current usage
SELECT
    pid,
    usename,
    application_name,
    state,
    pg_size_pretty(pg_total_relation_size('rule_repository')) AS table_size
FROM pg_stat_activity
WHERE datname = current_database();
```

### Connection Pool Exhausted

```bash
# Check pgBouncer stats
psql -h localhost -p 6432 -U pgbouncer pgbouncer -c "SHOW POOLS;"

# Increase pool size in pgbouncer.ini
default_pool_size = 50  # Increase from 25
```

### Slow Queries

```sql
-- Identify slow queries
SELECT
    query,
    calls,
    mean_exec_time,
    max_exec_time
FROM pg_stat_statements
WHERE query LIKE '%rule_%'
ORDER BY mean_exec_time DESC
LIMIT 10;

-- Add indexes
CREATE INDEX idx_rule_executions_at ON rule_executions(executed_at DESC);
CREATE INDEX idx_webhook_logs_at ON webhook_logs(called_at DESC);
```

## What's Next?

- **[Performance Tuning](Performance-Tuning)** - Optimize for maximum throughput
- **[Deployment](Deployment)** - Production deployment guide
- **[Troubleshooting](Troubleshooting)** - Debug common issues

---

**Previous**: [Installation Guide](Installation-Guide) | **Next**: [Performance Tuning](Performance-Tuning) →
