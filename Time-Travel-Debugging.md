# Time-Travel Debugging (v2.0.0)

## Overview

Time-travel debugging allows you to **replay and analyze** rule executions step-by-step using **event sourcing**. Every rule firing, fact change, and decision is captured as an immutable event, enabling powerful debugging capabilities.

### What is Event Sourcing?

**Event sourcing** stores every state change as an append-only log of events. Instead of just the final result, you get:
- **Complete execution history** - Every step recorded
- **Replay capability** - Reconstruct any point in time
- **Audit trail** - Immutable record of all changes
- **Root cause analysis** - Understand why rules fired (or didn't fire)

### Key Benefits

- 🐛 **Debug production issues** - Replay exact execution that caused the bug
- 📊 **Performance analysis** - Identify bottlenecks and slow rules
- ✅ **Testing & verification** - Validate rule behavior with assertions
- 📈 **Analytics** - Analyze rule execution patterns over time
- 🔍 **Compliance & audit** - Immutable record of all decisions

---

## Architecture

### Event Storage

```
GRL Rules → RETE Engine → Working Memory
                                ↓
                          Event Capture
                                ↓
                    ┌───────────┴───────────┐
                    ↓                       ↓
              In-Memory Cache       PostgreSQL Tables
              (Fast, session)       (Persistent, audit)
```

### PostgreSQL Schema

```sql
-- Main event log (append-only)
CREATE TABLE rule_execution_events (
    id BIGSERIAL PRIMARY KEY,
    session_id TEXT NOT NULL,
    step BIGINT NOT NULL,
    event_timestamp BIGINT NOT NULL,
    event_type TEXT NOT NULL,
    event_data JSONB NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Session metadata
CREATE TABLE rule_execution_sessions (
    session_id TEXT PRIMARY KEY,
    started_at BIGINT NOT NULL,
    completed_at BIGINT,
    rules_grl TEXT NOT NULL,
    initial_facts JSONB NOT NULL,
    final_facts JSONB,
    total_steps BIGINT DEFAULT 0,
    total_events BIGINT DEFAULT 0,
    status TEXT DEFAULT 'running',
    duration_ms BIGINT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Timeline branches (what-if scenarios)
CREATE TABLE rule_execution_timelines (
    timeline_id TEXT PRIMARY KEY,
    parent_session_id TEXT NOT NULL,
    branched_at_step BIGINT NOT NULL,
    modifications JSONB NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

---

## Usage

### Basic Debugging

```sql
-- Execute rules with debugging enabled
SELECT * FROM run_rule_engine_debug(
    '{"Order": {"total": 1500}}',
    'rule "Discount" { when Order.total > 1000 then Order.discount = 150; }'
);

-- Returns:
-- session_id         | total_steps | total_events | result
-- --------------------|-------------|--------------|------------------------
-- debug-2025-12-27... | 5           | 12          | {"Order": {...}}
```

### Retrieve Debug Events

```sql
-- Get all events for a session
SELECT * FROM debug_get_events('debug-2025-12-27-abc123');

-- Returns array of events:
[
    {
        "step": 1,
        "event_type": "RuleFired",
        "event_data": {
            "rule_name": "Discount",
            "salience": 0,
            "facts_changed": ["Order.discount"]
        }
    },
    {
        "step": 2,
        "event_type": "FactChanged",
        "event_data": {
            "fact_name": "Order.discount",
            "old_value": null,
            "new_value": 150
        }
    }
]
```

### Get Session Metadata

```sql
-- Get complete session information
SELECT debug_get_session('debug-2025-12-27-abc123');

-- Returns:
{
    "session_id": "debug-2025-12-27-abc123",
    "started_at": 1735344000000,
    "completed_at": 1735344005000,
    "duration_ms": 5000,
    "total_steps": 5,
    "total_events": 12,
    "status": "completed",
    "rules_grl": "rule \"Discount\" {...}",
    "initial_facts": {"Order": {"total": 1500}},
    "final_facts": {"Order": {"total": 1500, "discount": 150}}
}
```

### List All Sessions

```sql
-- List all debug sessions
SELECT * FROM debug_list_sessions();

-- Returns table:
-- session_id           | started_at   | duration_ms | total_steps | status
-- ---------------------|--------------|-------------|-------------|----------
-- debug-2025-12-27-... | 1735344000   | 5000        | 5           | completed
-- debug-2025-12-27-... | 1735344100   | 3200        | 3           | completed
```

---

## Event Types

### RuleFired

Triggered when a rule's conditions match and actions execute.

```json
{
    "event_type": "RuleFired",
    "event_data": {
        "rule_name": "VIPDiscount",
        "salience": 10,
        "facts_changed": ["Customer.vip", "Order.discount"],
        "conditions_matched": true
    }
}
```

### FactChanged

Triggered when a fact value is modified.

```json
{
    "event_type": "FactChanged",
    "event_data": {
        "fact_name": "Order.discount",
        "old_value": null,
        "new_value": 150,
        "changed_by": "VIPDiscount"
    }
}
```

### FactAdded

Triggered when a new fact is added to working memory.

```json
{
    "event_type": "FactAdded",
    "event_data": {
        "fact_name": "Customer.loyaltyPoints",
        "value": 500,
        "added_by": "LoyaltyRule"
    }
}
```

### ConditionEvaluated

Triggered when a rule condition is evaluated.

```json
{
    "event_type": "ConditionEvaluated",
    "event_data": {
        "rule_name": "Discount",
        "condition": "Order.total > 1000",
        "result": true,
        "facts_used": ["Order.total"]
    }
}
```

---

## Debug Configuration

### Enable/Disable Debug Mode

```sql
-- Enable debug mode (default)
SELECT debug_enable();

-- Disable debug mode (better performance)
SELECT debug_disable();

-- Check current status
SELECT * FROM debug_status();
-- Returns: { "debug_enabled": true, "persistence_enabled": false }
```

### PostgreSQL Persistence

By default, debug events are stored **in-memory only** (fast, session-scoped). Enable PostgreSQL persistence for:
- Production debugging
- Long-term audit trails
- Cross-session analysis

```sql
-- Enable PostgreSQL persistence
SELECT debug_enable_persistence();

-- Disable persistence (in-memory only)
SELECT debug_disable_persistence();

-- Check persistence status
SELECT * FROM debug_status();
```

---

## Management Functions

### Delete Sessions

```sql
-- Delete a specific session
SELECT debug_delete_session('debug-2025-12-27-abc123');
-- Returns: true

-- Clear all debug data (use with caution!)
SELECT debug_clear_all_sessions();
-- Returns: { "sessions_deleted": 42, "events_deleted": 1250 }
```

### Session Filtering

```sql
-- Get sessions by date range
SELECT * FROM debug_list_sessions()
WHERE started_at BETWEEN 1735344000000 AND 1735430400000;

-- Get failed sessions
SELECT * FROM debug_list_sessions()
WHERE status = 'failed';

-- Get long-running sessions
SELECT * FROM debug_list_sessions()
WHERE duration_ms > 5000
ORDER BY duration_ms DESC;
```

---

## Advanced Use Cases

### Performance Analysis

```sql
-- Find slowest rule firings
WITH events AS (
    SELECT jsonb_array_elements(debug_get_events('session-id')) AS event
)
SELECT
    event->>'rule_name' AS rule,
    COUNT(*) AS fire_count,
    AVG((event->'event_data'->>'duration_ms')::NUMERIC) AS avg_duration
FROM events
WHERE event->>'event_type' = 'RuleFired'
GROUP BY rule
ORDER BY avg_duration DESC;
```

### Root Cause Analysis

```sql
-- Trace why a specific fact changed
WITH events AS (
    SELECT
        step,
        event_type,
        event_data
    FROM jsonb_to_recordset(debug_get_events('session-id'))
         AS x(step BIGINT, event_type TEXT, event_data JSONB)
)
SELECT step, event_type, event_data
FROM events
WHERE event_data->>'fact_name' = 'Order.discount'
   OR event_data->'facts_changed' ? 'Order.discount'
ORDER BY step;
```

### Compliance Reporting

```sql
-- Generate audit report
SELECT
    s.session_id,
    s.started_at,
    s.duration_ms,
    COUNT(e.id) AS total_events,
    COUNT(CASE WHEN e.event_type = 'RuleFired' THEN 1 END) AS rules_fired,
    s.initial_facts,
    s.final_facts
FROM rule_execution_sessions s
LEFT JOIN rule_execution_events e ON s.session_id = e.session_id
WHERE s.created_at >= NOW() - INTERVAL '7 days'
GROUP BY s.session_id
ORDER BY s.started_at DESC;
```

---

## Performance Impact

### Overhead Comparison

| Mode | Overhead | Use Case |
|------|----------|----------|
| **Debug disabled** | 0% | Production (no debugging needed) |
| **In-memory debug** | 5-15% | Development, testing |
| **PostgreSQL persistence** | 10-25% | Production debugging, audit trail |

### Optimization Tips

1. **Disable debug in production** unless actively debugging:
   ```sql
   SELECT debug_disable();
   ```

2. **Use in-memory mode** for development:
   ```sql
   SELECT debug_enable();
   SELECT debug_disable_persistence();
   ```

3. **Enable persistence selectively** for critical operations:
   ```sql
   -- Before critical operation
   SELECT debug_enable_persistence();

   -- Execute
   SELECT run_rule_engine_debug(...);

   -- After
   SELECT debug_disable_persistence();
   ```

4. **Clean up old sessions** regularly:
   ```sql
   DELETE FROM rule_execution_sessions
   WHERE created_at < NOW() - INTERVAL '30 days';
   ```

---

## What-If Scenarios (Future - v2.1.0)

Time-travel debugging will support **branching timelines** for what-if analysis:

```sql
-- Branch from a specific step
SELECT debug_create_branch(
    'session-id',
    5,  -- Branch from step 5
    '{"Order": {"total": 2000}}'  -- Modify facts
);

-- Compare timelines
SELECT debug_compare_timelines('original-session', 'branch-timeline');
```

---

## Best Practices

### Development

```sql
-- ✅ Always use debug mode in development
SELECT debug_enable();
SELECT debug_disable_persistence();  -- Fast, in-memory

-- Run tests with debug
SELECT * FROM run_rule_engine_debug(...);

-- Analyze results
SELECT debug_get_events(session_id);
```

### Production

```sql
-- ❌ Disable debug by default for performance
SELECT debug_disable();

-- ✅ Enable only for troubleshooting
SELECT debug_enable();
SELECT debug_enable_persistence();  -- Persistent audit trail

-- Execute problematic scenario
SELECT * FROM run_rule_engine_debug(...);

-- Analyze and disable
SELECT debug_get_events(session_id);
SELECT debug_disable();
```

### Testing

```sql
-- ✅ Verify rule behavior with assertions
DO $$
DECLARE
    session_id TEXT;
    events JSONB;
BEGIN
    -- Execute with debug
    SELECT s.session_id INTO session_id
    FROM run_rule_engine_debug(...) s;

    -- Get events
    events := debug_get_events(session_id);

    -- Assertions
    ASSERT jsonb_array_length(events) = 5, 'Expected 5 events';
    ASSERT events->0->>'event_type' = 'RuleFired', 'First event should be RuleFired';
END $$;
```

---

## Troubleshooting

### No Events Captured

**Problem**: `debug_get_events()` returns empty array

**Solutions**:
1. Verify debug is enabled: `SELECT debug_status();`
2. Check persistence setting matches storage location
3. Ensure `run_rule_engine_debug()` was used (not `run_rule_engine()`)

### High Memory Usage

**Problem**: Memory consumption grows with debug enabled

**Solutions**:
1. Use PostgreSQL persistence: `SELECT debug_enable_persistence();`
2. Delete old sessions: `SELECT debug_delete_session(session_id);`
3. Disable debug when not needed: `SELECT debug_disable();`

### Slow Performance

**Problem**: Rules execute slowly with debug enabled

**Expected**: 5-25% overhead depending on persistence mode

**Solutions**:
1. Disable debug: `SELECT debug_disable();`
2. Use in-memory mode: `SELECT debug_disable_persistence();`
3. Only debug specific scenarios, not all production traffic

---

## See Also

- [RETE Engine](RETE-Engine) - High-performance rule execution
- [Forward Chaining](Forward-Chaining) - Traditional execution mode
- [Performance Tuning](Performance-Tuning) - Optimization strategies
- [Troubleshooting](Troubleshooting) - Common issues and solutions

---

**Version**: 2.0.0
**Last Updated**: December 27, 2025
