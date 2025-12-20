# Webhook Overview (v1.5.0+)

**Available since:** v1.5.0

Send HTTP requests from PostgreSQL using the rule engine's webhook system. Perfect for integrating with external APIs, sending notifications, and triggering external workflows.

## Quick Start

```sql
-- 1. Register a webhook
SELECT rule_webhook_register(
    'slack_alerts',
    'https://hooks.slack.com/services/YOUR/WEBHOOK/URL',
    'POST',
    '{"Content-Type": "application/json"}'::JSONB,
    'Slack notification webhook',
    10000,  -- 10 second timeout
    3       -- retry up to 3 times
);

-- 2. Call the webhook
SELECT rule_webhook_call(
    1,  -- webhook_id
    '{"text": "Order #12345 placed: $2500", "channel": "#sales"}'::JSONB
);

-- 3. Check webhook status
SELECT * FROM webhook_status_summary;
```

## Core Concepts

### Webhook Registration

Register webhooks once, use them multiple times:

```sql
SELECT rule_webhook_register(
    webhook_name TEXT,      -- Unique identifier
    url TEXT,               -- Target HTTP endpoint
    method TEXT,            -- GET, POST, PUT, DELETE
    headers JSONB,          -- Custom headers (e.g., auth tokens)
    description TEXT,       -- Documentation
    timeout_ms INT,         -- Request timeout (default: 30000)
    max_retries INT         -- Retry attempts (default: 3)
);
```

**Returns:** `webhook_id` (integer)

### Making Requests

```sql
SELECT rule_webhook_call(
    webhook_id INT,
    payload JSONB  -- Request body (for POST/PUT)
);
```

**Returns:** Response as TEXT

### Query Parameters

For GET requests with query parameters:

```sql
-- Example: GET /api/users?status=active&limit=10
SELECT rule_webhook_call(
    webhook_id,
    '{"status": "active", "limit": 10}'::JSONB
);
```

The payload is automatically converted to query parameters for GET requests.

## Features

### 🔁 Automatic Retry with Exponential Backoff

Failed requests are automatically retried:

```
Attempt 1: Immediate
Attempt 2: Wait 1 second
Attempt 3: Wait 2 seconds
Attempt 4: Wait 4 seconds
```

Status codes triggering retry: 408, 429, 500, 502, 503, 504

### 📊 Performance Monitoring

Track webhook performance and reliability:

```sql
-- Summary view
SELECT * FROM webhook_status_summary;
-- webhook_id | webhook_name | total_calls | success_count | failure_count | avg_latency_ms

-- Detailed logs
SELECT * FROM webhook_logs
WHERE webhook_id = 1
ORDER BY called_at DESC
LIMIT 10;
```

### 🔐 Secure Headers

Store authentication tokens securely:

```sql
SELECT rule_webhook_register(
    'stripe_api',
    'https://api.stripe.com/v1/charges',
    'POST',
    '{
        "Content-Type": "application/json",
        "Authorization": "Bearer sk_test_your_stripe_secret_key"
    }'::JSONB,
    'Stripe payment API',
    15000,
    3
);
```

**⚠️ Security Note:** Headers are stored in plain text in `rule_webhooks` table. For sensitive credentials, consider using:
- Environment variables
- PostgreSQL password encryption
- External secret management (Vault, AWS Secrets Manager)

### ⏱️ Configurable Timeouts

Set per-webhook timeouts:

```sql
-- Fast timeout for quick APIs
SELECT rule_webhook_register(
    'cache_invalidation',
    'https://cache.internal/invalidate',
    'POST',
    '{}'::JSONB,
    'Cache invalidation',
    1000,  -- 1 second timeout
    1      -- no retries
);

-- Long timeout for slow external APIs
SELECT rule_webhook_register(
    'ml_prediction',
    'https://ml-api.example.com/predict',
    'POST',
    '{"Content-Type": "application/json"}'::JSONB,
    'ML prediction service',
    60000,  -- 60 second timeout
    2
);
```

## Use Cases

### 1. Slack Notifications

```sql
-- Register Slack webhook
SELECT rule_webhook_register(
    'slack_orders',
    'https://hooks.slack.com/services/T00/B00/XXXX',
    'POST',
    '{"Content-Type": "application/json"}'::JSONB,
    'Order notifications',
    10000,
    3
);

-- Send notification from trigger
CREATE OR REPLACE FUNCTION notify_slack_on_order()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.total_amount > 1000 THEN
        PERFORM rule_webhook_call(
            1,  -- slack_orders webhook_id
            json_build_object(
                'text', format('🎉 High-value order: $%s from customer #%s',
                              NEW.total_amount,
                              NEW.customer_id),
                'channel', '#sales'
            )::JSONB
        );
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER high_value_order_alert
AFTER INSERT ON orders
FOR EACH ROW
EXECUTE FUNCTION notify_slack_on_order();
```

### 2. Webhook Chains

```sql
-- Trigger multiple webhooks in sequence
CREATE OR REPLACE FUNCTION process_payment(order_id INT)
RETURNS VOID AS $$
DECLARE
    payment_response TEXT;
    shipping_response TEXT;
BEGIN
    -- 1. Charge payment
    payment_response := rule_webhook_call(
        (SELECT id FROM rule_webhooks WHERE webhook_name = 'stripe_charge'),
        json_build_object('order_id', order_id)::JSONB
    );

    -- 2. Create shipment
    shipping_response := rule_webhook_call(
        (SELECT id FROM rule_webhooks WHERE webhook_name = 'shipstation_create'),
        json_build_object('order_id', order_id)::JSONB
    );

    -- 3. Send confirmation email
    PERFORM rule_webhook_call(
        (SELECT id FROM rule_webhooks WHERE webhook_name = 'sendgrid_email'),
        json_build_object(
            'to', (SELECT email FROM customers WHERE id = order_id),
            'template', 'order_confirmation'
        )::JSONB
    );
END;
$$ LANGUAGE plpgsql;
```

### 3. External Validation

```sql
-- Validate email addresses via API
SELECT rule_webhook_register(
    'email_validator',
    'https://api.emailvalidation.com/validate',
    'GET',
    '{"X-API-Key": "your-api-key"}'::JSONB,
    'Email validation service',
    5000,
    2
);

-- Use in validation trigger
CREATE OR REPLACE FUNCTION validate_customer_email()
RETURNS TRIGGER AS $$
DECLARE
    validation_result TEXT;
    is_valid BOOLEAN;
BEGIN
    validation_result := rule_webhook_call(
        (SELECT id FROM rule_webhooks WHERE webhook_name = 'email_validator'),
        json_build_object('email', NEW.email)::JSONB
    );

    is_valid := (validation_result::JSONB->>'valid')::BOOLEAN;

    IF NOT is_valid THEN
        RAISE EXCEPTION 'Invalid email address: %', NEW.email;
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

### 4. Cache Invalidation

```sql
-- Invalidate CDN cache on content update
SELECT rule_webhook_register(
    'cdn_purge',
    'https://api.cloudflare.com/client/v4/zones/ZONE_ID/purge_cache',
    'POST',
    '{
        "Content-Type": "application/json",
        "Authorization": "Bearer YOUR_CF_TOKEN"
    }'::JSONB,
    'Cloudflare cache purge',
    10000,
    2
);

CREATE TRIGGER purge_cdn_on_update
AFTER UPDATE ON blog_posts
FOR EACH ROW
WHEN (OLD.content IS DISTINCT FROM NEW.content)
EXECUTE FUNCTION purge_cdn_cache();

CREATE OR REPLACE FUNCTION purge_cdn_cache()
RETURNS TRIGGER AS $$
BEGIN
    PERFORM rule_webhook_call(
        (SELECT id FROM rule_webhooks WHERE webhook_name = 'cdn_purge'),
        json_build_object(
            'files', ARRAY[format('https://blog.example.com/posts/%s', NEW.slug)]
        )::JSONB
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

## Management Functions

### List All Webhooks

```sql
SELECT id, webhook_name, url, method, description
FROM rule_webhooks
ORDER BY created_at DESC;
```

### Update Webhook

```sql
UPDATE rule_webhooks
SET url = 'https://new-endpoint.example.com',
    timeout_ms = 15000
WHERE webhook_name = 'my_webhook';
```

### Delete Webhook

```sql
DELETE FROM rule_webhooks
WHERE webhook_name = 'old_webhook';
```

### Clear Webhook Logs

```sql
-- Delete logs older than 30 days
DELETE FROM webhook_logs
WHERE called_at < NOW() - INTERVAL '30 days';
```

## Monitoring and Debugging

### Check Webhook Health

```sql
-- Webhooks with high failure rates
SELECT
    webhook_name,
    total_calls,
    success_count,
    failure_count,
    ROUND((failure_count::NUMERIC / NULLIF(total_calls, 0)) * 100, 2) AS failure_rate_pct,
    avg_latency_ms
FROM webhook_status_summary
WHERE total_calls > 0
ORDER BY failure_rate_pct DESC;
```

### Recent Failures

```sql
SELECT
    w.webhook_name,
    l.status_code,
    l.error_message,
    l.called_at,
    l.payload
FROM webhook_logs l
JOIN rule_webhooks w ON l.webhook_id = w.id
WHERE l.success = false
ORDER BY l.called_at DESC
LIMIT 20;
```

### Latency Analysis

```sql
-- Slowest webhooks
SELECT
    webhook_name,
    avg_latency_ms,
    total_calls
FROM webhook_status_summary
WHERE total_calls > 10
ORDER BY avg_latency_ms DESC;
```

## Performance Tips

1. **✅ Use Async Patterns**: Webhooks are synchronous - consider using background jobs for non-critical notifications
2. **✅ Set Appropriate Timeouts**: Fast APIs = low timeout, external APIs = higher timeout
3. **✅ Monitor Retry Rates**: High retry rates indicate unstable external services
4. **✅ Clean Old Logs**: Periodically delete old webhook_logs to prevent table bloat
5. **✅ Cache Webhook IDs**: Look up webhook_id once and reuse instead of querying by name repeatedly

## Troubleshooting

### Common Issues

**"Connection timeout"**
- Increase `timeout_ms` for slow endpoints
- Check if external service is reachable from database server
- Verify firewall/security group rules allow outbound HTTPS

**"SSL certificate verify failed"**
- Ensure system CA certificates are up to date
- Check if external service has valid SSL certificate
- For internal services, use HTTP instead of HTTPS (not recommended for production)

**"Too many retries"**
- External service may be down or rate-limiting requests
- Reduce `max_retries` or increase backoff delay
- Check webhook_logs for specific error messages

**High latency**
- External API may be slow
- Network latency between database and external service
- Consider caching responses if applicable

See [Troubleshooting](Troubleshooting) for more debugging steps.

## API Reference

Full function reference: [Webhook Functions](Webhook-Functions)

## What's Next?

- **[External Data Sources](Data-Source-Overview)** - Fetch data from REST APIs (v1.6.0+)
- **[Event Triggers](Event-Trigger-Functions)** - Automatic rule execution
- **[Performance Tuning](Performance-Tuning)** - Optimize webhook performance

---

**Previous**: [Rule Repository Overview](Rule-Repository-Overview) | **Next**: [External Data Sources](Data-Source-Overview) →
