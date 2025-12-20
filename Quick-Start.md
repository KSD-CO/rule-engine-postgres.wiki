# Quick Start - 5 Minutes

Get started with rule-engine-postgres in 5 minutes.

## Step 1: Install Extension

See [Installation Guide](Installation-Guide) for detailed instructions.

```bash
# Quick install (Ubuntu/Debian)
curl -fsSL https://raw.githubusercontent.com/KSD-CO/rule-engine-postgres/main/quick-install.sh | bash
```

## Step 2: Enable Extension

**IMPORTANT:** Install `pgcrypto` first (required for v1.6.0+):

```sql
-- Connect to your database
psql -U postgres -d your_database

-- Install pgcrypto (required for credential encryption)
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- Install rule engine
CREATE EXTENSION rule_engine_postgre_extensions;

-- Verify installation
SELECT rule_engine_version();
-- Returns: 1.6.0
```

## Step 3: Save Your First Rule

```sql
SELECT rule_save(
    'discount_rules',
    'rule "VolumeDiscount" {
        salience 10;
        when
            Customer.orderTotal > 1000
        then
            Customer.discountPercent = 10;
            Customer.discountReason = "Volume discount applied";
    }',
    '1.0.0',
    'Customer discount rules',
    'Initial version'
);
```

## Step 4: Execute the Rule

```sql
SELECT rule_execute_by_name(
    'discount_rules',
    '{"Customer": {"orderTotal": 2500}}',
    NULL
)::jsonb;
```

Result:
```json
{
  "Customer": {
    "orderTotal": 2500,
    "discountPercent": 10,
    "discountReason": "Volume discount applied"
  }
}
```

## Step 5: Query with Backward Chaining

```sql
-- Save eligibility rule
SELECT rule_save(
    'eligibility_rules',
    'rule "CanVote" {
        when User.Age >= 18
        then User.CanVote = true;
    }',
    '1.0.0',
    'Eligibility rules',
    'Initial version'
);

-- Query: Can user vote?
SELECT rule_can_prove_by_name(
    'eligibility_rules',
    '{"User": {"Age": 25}}',
    'User.CanVote == true',
    NULL
);
-- Returns: true
```

## Step 6: Create Event Trigger (Auto-Execute Rules)

```sql
-- Create orders table
CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    customer_id INT,
    total_amount NUMERIC(10, 2),
    discount_amount NUMERIC(10, 2) DEFAULT 0,
    final_amount NUMERIC(10, 2)
);

-- Save discount rule
SELECT rule_save(
    'auto_discount',
    'rule "AutoDiscount" {
        when Order.total_amount > 100
        then Order.discount_amount = Order.total_amount * 0.1;
             Order.final_amount = Order.total_amount - Order.discount_amount;
    }',
    '1.0.0',
    'Automatic discount on orders',
    'Initial version'
);

-- Create trigger to auto-apply on INSERT
SELECT rule_trigger_create(
    'order_auto_discount',
    'orders',
    'auto_discount',
    'INSERT'
);

-- Insert order - discount applied automatically!
INSERT INTO orders (customer_id, total_amount)
VALUES (123, 150.00)
RETURNING *;

-- Result: discount_amount = 15.00, final_amount = 135.00 (automatic!)
```

## Step 7: Use External Data Source (v1.6.0+) 🆕

```sql
-- Register external fraud detection API
SELECT rule_datasource_register(
    'fraud_check',
    'https://api.fraud-detector.example.com',
    'api_key',
    '{"Content-Type": "application/json"}'::JSONB,
    'Fraud detection service',
    5000,
    300
);

-- Set encrypted API key
SELECT rule_datasource_auth_set(1, 'api_key', 'your-secret-api-key');
-- ✅ Stored encrypted with AES-256

-- Fetch fraud score (with automatic caching)
SELECT rule_datasource_fetch(
    1,
    '/v1/check/customer123',
    '{"amount": 5000}'::JSONB
)::jsonb;
-- Result cached for 300 seconds (5 minutes)

-- View cache stats
SELECT * FROM datasource_cache_stats;
```

## Step 8: Send Webhook Notification (v1.5.0+)

```sql
-- Register Slack webhook
SELECT rule_webhook_register(
    'slack_alerts',
    'https://hooks.slack.com/services/YOUR/WEBHOOK/URL',
    'POST',
    '{"Content-Type": "application/json"}'::JSONB,
    'Slack alert notifications',
    10000,
    3
);

-- Send alert
SELECT rule_webhook_call(
    1,
    '{"text": "High-value order detected: $5000", "channel": "#alerts"}'::JSONB
);

-- Check webhook status
SELECT * FROM webhook_status_summary;
```

## What's Next?

- **[Rule Repository Overview](Rule-Repository-Overview)** - Learn about versioning
- **[Event Triggers](Event-Trigger-Functions)** - Automatic rule execution
- **[Webhooks](Webhook-Overview)** - HTTP callouts from rules (v1.5.0+)
- **[External Data Sources](Data-Source-Overview)** - REST API integration (v1.6.0+)
- **[Load Testing](Load-Testing)** - Performance benchmarks
- **[Forward Chaining](Forward-Chaining)** - Deep dive into forward chaining
- **[Backward Chaining](Backward-Chaining)** - Goal-driven reasoning

## Performance Tips

- ✅ Use `rule_execute_by_name()` instead of inline GRL for better performance
- ✅ Enable caching for external data sources (default: 300s)
- ✅ Use salience to control rule execution order
- ✅ Monitor performance with built-in views

See [Performance Tuning](Performance-Tuning) for more optimization strategies.

---

**Previous**: [Installation Guide](Installation-Guide) | **Next**: [Rule Repository Overview](Rule-Repository-Overview) →
