# External Data Sources (v1.6.0+)

Fetch data from external REST APIs directly in your rules with built-in caching, retry logic, and AES-256 encrypted credentials.

## 🚀 Quick Start

```sql
-- 1. Register external API
SELECT rule_datasource_register(
    'fraud_api',
    'https://api.fraud-check.example.com',
    'api_key',
    '{"Content-Type": "application/json"}'::JSONB,
    'Fraud detection service',
    5000,
    300
);

-- 2. Set encrypted credentials
SELECT rule_datasource_auth_set(1, 'api_key', 'your-secret-key');
-- ✅ Stored encrypted with AES-256 using pgcrypto

-- 3. Fetch data (with automatic caching)
SELECT rule_datasource_fetch(
    1,
    '/v1/score/customer123',
    '{"amount": 5000}'::JSONB
)::jsonb;

-- 4. Monitor performance
SELECT * FROM datasource_cache_stats;
```

## 🔐 Credential Encryption

**IMPORTANT:** Requires `pgcrypto` extension (v1.6.0+)

```sql
-- Install pgcrypto first
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE EXTENSION rule_engine_postgre_extensions;
```

### How It Works

1. **AES-256 Encryption** - Credentials encrypted at rest
2. **Transparent Decryption** - Auto-decrypted during API calls
3. **Secure Storage** - No plaintext credentials in database
4. **Audit Trail** - View encrypted credential status

```sql
-- Verify encryption
SELECT * FROM datasource_encryption_audit;
-- Shows: encrypted_preview: "ww0EBwMC..." (encrypted blob)
```

## 📡 API Functions

### Register Data Source

```sql
SELECT rule_datasource_register(
    name TEXT,              -- Unique name
    base_url TEXT,          -- API base URL
    auth_type TEXT,         -- 'none', 'api_key', 'bearer', 'basic', 'oauth2'
    default_headers JSONB,  -- Default HTTP headers
    description TEXT,       -- Description
    timeout_ms INT,         -- Request timeout (default: 5000)
    cache_ttl_seconds INT   -- Cache TTL (default: 300)
) RETURNS INT;              -- datasource_id
```

**Example:**
```sql
SELECT rule_datasource_register(
    'user_service',
    'https://api.myservice.com',
    'bearer',
    '{"Content-Type": "application/json", "Accept": "application/json"}'::JSONB,
    'User profile service',
    10000,
    600
);
```

### Set Authentication Credentials

```sql
SELECT rule_datasource_auth_set(
    datasource_id INT,
    auth_type TEXT,     -- Must match registered type
    credentials TEXT    -- Will be encrypted
) RETURNS BOOLEAN;
```

**Supported Auth Types:**
- `none` - No authentication
- `api_key` - API key in header
- `bearer` - Bearer token  
- `basic` - Basic HTTP auth
- `oauth2` - OAuth2 token

**Examples:**
```sql
-- API Key
SELECT rule_datasource_auth_set(1, 'api_key', 'sk-abc123...');

-- Bearer Token
SELECT rule_datasource_auth_set(2, 'bearer', 'eyJhbGc...');

-- Basic Auth (username:password)
SELECT rule_datasource_auth_set(3, 'basic', 'user:pass');
```

### Fetch Data

```sql
SELECT rule_datasource_fetch(
    datasource_id INT,
    endpoint TEXT,       -- API endpoint path
    params JSONB         -- Query parameters or request body
) RETURNS JSONB;
```

**Examples:**
```sql
-- GET request with query params
SELECT rule_datasource_fetch(
    1,
    '/users/123',
    '{}'::JSONB
)::jsonb;

-- POST request with body
SELECT rule_datasource_fetch(
    1,
    '/fraud/check',
    '{"customerId": "C123", "amount": 5000}'::JSONB
)::jsonb;
```

## 🚀 Performance Features

### 1. LRU Caching

Automatic caching with configurable TTL:

```sql
-- Configure cache TTL (in seconds)
SELECT rule_datasource_register(
    'api_name',
    'https://api.example.com',
    'api_key',
    '{}'::JSONB,
    'Description',
    5000,
    3600  -- Cache for 1 hour
);

-- Check cache performance
SELECT * FROM datasource_cache_stats;
-- Target: cache_hit_rate > 0.85 (85%+)
```

### 2. Connection Pooling

HTTP connections are automatically reused:
- **10 idle connections per host**
- Reduces connection overhead
- Improves throughput

### 3. Automatic Retry

Exponential backoff for failed requests:

```sql
-- Retries configured per datasource
SELECT rule_datasource_register(
    'unreliable_api',
    'https://api.example.com',
    'api_key',
    '{}'::JSONB,
    'Sometimes fails',
    5000,
    300
);
-- Default: 3 retries with exponential backoff
```

## 📊 Monitoring

### Cache Statistics

```sql
SELECT * FROM datasource_cache_stats;
```

**Columns:**
- `datasource_id` - Data source ID
- `datasource_name` - Data source name
- `cache_hits` - Number of cache hits
- `cache_misses` - Number of cache misses
- `cache_hit_rate` - Hit rate (0.0-1.0)

**Target:** cache_hit_rate > 0.85

### Performance Stats

```sql
SELECT * FROM datasource_performance_stats;
```

**Columns:**
- `datasource_id` - Data source ID
- `total_requests` - Total API calls
- `avg_latency_ms` - Average latency
- `error_rate` - Error rate (0.0-1.0)
- `last_used` - Last usage timestamp

### Status Summary

```sql
SELECT * FROM datasource_status_summary;
```

Shows overall health of all data sources.

## 💼 Use Cases

### Fraud Detection

```sql
-- Register fraud detection API
SELECT rule_datasource_register(
    'fraud_detector',
    'https://api.fraud-check.com',
    'api_key',
    '{"Content-Type": "application/json"}'::JSONB,
    'Fraud detection service',
    5000,
    300
);

-- Set API key
SELECT rule_datasource_auth_set(1, 'api_key', 'fk_live_...');

-- Create rule that checks fraud score
SELECT rule_save(
    'fraud_check',
    'rule "CheckFraud" {
        when Order.amount > 1000
        then Order.fraudScore = datasource_fetch(1, "/check", Order);
             Order.approved = Order.fraudScore < 0.5;
    }',
    '1.0.0',
    'Fraud detection rule',
    'Initial version'
);
```

### Credit Scoring

```sql
-- Register credit bureau API
SELECT rule_datasource_register(
    'credit_bureau',
    'https://api.creditbureau.com',
    'oauth2',
    '{"Content-Type": "application/json"}'::JSONB,
    'Credit score lookup',
    10000,
    3600  -- Cache scores for 1 hour
);

-- Fetch credit score in rule
SELECT rule_datasource_fetch(
    2,
    '/v1/score/SSN123456789',
    '{}'::JSONB
)::jsonb;
```

### Address Validation

```sql
-- Register address validation API
SELECT rule_datasource_register(
    'address_validator',
    'https://api.smartystreets.com',
    'api_key',
    '{}'::JSONB,
    'Address validation service',
    5000,
    86400  -- Cache validated addresses for 24 hours
);
```

## 🔒 Security Best Practices

1. **Always encrypt credentials**
   ```sql
   -- Required: Install pgcrypto first
   CREATE EXTENSION IF NOT EXISTS pgcrypto;
   ```

2. **Use environment-specific credentials**
   ```sql
   -- Dev environment
   SELECT rule_datasource_auth_set(1, 'api_key', 'sk-test-...');
   
   -- Production (different credentials)
   SELECT rule_datasource_auth_set(1, 'api_key', 'sk-live-...');
   ```

3. **Monitor access**
   ```sql
   -- Check who/when credentials were set
   SELECT * FROM datasource_encryption_audit;
   ```

4. **Rotate credentials regularly**
   ```sql
   -- Update credentials
   SELECT rule_datasource_auth_set(1, 'api_key', 'new-key-here');
   ```

## 🛠️ Troubleshooting

See [Troubleshooting - External Data Source Issues](Troubleshooting#external-data-source-issues)

---

**See also:** [Webhooks](Webhook-Overview) | [Core Functions](Core-Functions) | [Data Source Functions](Data-Source-Functions)
