# Rule Repository Overview

Manage rules with semantic versioning, audit trails, and lifecycle management.

## Overview

The **Rule Repository** (introduced in v1.1.0) provides:

- ✅ **Semantic Versioning** - Version rules with SemVer (1.0.0, 1.1.0, etc.)
- ✅ **Audit Trail** - Track who created, modified, and when
- ✅ **Rule Lifecycle** - Active, deprecated, archived states
- ✅ **Pre-compilation** - 10-50x faster than inline GRL
- ✅ **Tagging** - Organize rules with custom tags
- ✅ **Description & Notes** - Document rule purpose and changes

## Quick Start

### Save a Rule

\`\`\`sql
SELECT rule_save(
    'discount_rules',              -- rule_name
    'rule "VolumeDiscount" {
        when Customer.orderTotal > 1000
        then Customer.discountPercent = 10;
    }',                            -- grl_code
    '1.0.0',                       -- version
    'Customer discount rules',     -- description
    'Initial version'              -- notes
);
\`\`\`

**Returns:** `rule_id` (integer)

### Execute Saved Rule

\`\`\`sql
SELECT rule_execute_by_name(
    'discount_rules',
    '{"Customer": {"orderTotal": 2500}}',
    NULL  -- Use latest version
)::jsonb;
\`\`\`

**Result:**
\`\`\`json
{
  "Customer": {
    "orderTotal": 2500,
    "discountPercent": 10
  }
}
\`\`\`

## Semantic Versioning

### Version Format

Follow SemVer: `MAJOR.MINOR.PATCH`

- **MAJOR**: Incompatible changes (e.g., 1.0.0 → 2.0.0)
- **MINOR**: Backward-compatible features (e.g., 1.0.0 → 1.1.0)
- **PATCH**: Bug fixes (e.g., 1.0.0 → 1.0.1)

### Saving Versions

\`\`\`sql
-- Initial version
SELECT rule_save('my_rule', 'rule "R1" { ... }', '1.0.0', 'Initial', '');

-- Minor update (new feature)
SELECT rule_save('my_rule', 'rule "R1" { ... } rule "R2" { ... }', '1.1.0', 'Added R2', 'Added new discount rule');

-- Bug fix
SELECT rule_save('my_rule', 'rule "R1_fixed" { ... }', '1.0.1', 'Fix R1', 'Fixed calculation bug');

-- Breaking change
SELECT rule_save('my_rule', 'rule "NewLogic" { ... }', '2.0.0', 'Redesign', 'Complete rewrite');
\`\`\`

### Version Selection

\`\`\`sql
-- Use latest version (default)
SELECT rule_execute_by_name('my_rule', '{}', NULL);

-- Use specific version
SELECT rule_execute_by_name(
    'my_rule',
    '{}',
    '{"version": "1.0.0"}'::JSONB
);

-- Use latest stable (non-beta)
SELECT rule_execute_by_name(
    'my_rule',
    '{}',
    '{"stable": true}'::JSONB
);
\`\`\`

## Rule Lifecycle

### States

- **active** - Default state, ready for execution
- **deprecated** - Still works but marked for removal
- **archived** - Historical, not recommended for use

### Change State

\`\`\`sql
-- Deprecate old version
UPDATE rule_repository
SET status = 'deprecated',
    notes = notes || ' [Deprecated: Use v2.0.0 instead]'
WHERE rule_name = 'my_rule'
  AND version = '1.0.0';

-- Archive ancient versions
UPDATE rule_repository
SET status = 'archived'
WHERE rule_name = 'my_rule'
  AND version < '1.0.0';
\`\`\`

### Query by State

\`\`\`sql
-- Active rules only
SELECT rule_name, version, description
FROM rule_repository
WHERE status = 'active'
ORDER BY rule_name, version DESC;

-- Deprecated rules (candidates for removal)
SELECT rule_name, version, created_at
FROM rule_repository
WHERE status = 'deprecated';
\`\`\`

## Tagging

### Add Tags

\`\`\`sql
-- Save with tags
SELECT rule_save(
    'fraud_detection',
    'rule "HighRisk" { ... }',
    '1.0.0',
    'Fraud detection rules',
    'Initial version'
);

-- Add tags after save
UPDATE rule_repository
SET tags = ARRAY['security', 'fraud', 'high-priority']
WHERE rule_name = 'fraud_detection'
  AND version = '1.0.0';
\`\`\`

### Query by Tag

\`\`\`sql
-- Find all security-related rules
SELECT rule_name, version, description
FROM rule_repository
WHERE 'security' = ANY(tags);

-- Multiple tags (AND)
SELECT rule_name, version
FROM rule_repository
WHERE tags @> ARRAY['fraud', 'high-priority'];

-- Multiple tags (OR)
SELECT rule_name, version
FROM rule_repository
WHERE tags && ARRAY['fraud', 'compliance'];
\`\`\`

## Audit Trail

### Track Changes

Every rule save records:
- `created_at` - Timestamp when rule was created
- `created_by` - User who created the rule (defaults to current_user)
- `notes` - Change description

\`\`\`sql
-- View audit history
SELECT
    rule_name,
    version,
    created_at,
    created_by,
    notes
FROM rule_repository
WHERE rule_name = 'discount_rules'
ORDER BY created_at DESC;
\`\`\`

**Example result:**
| rule_name | version | created_at | created_by | notes |
|-----------|---------|------------|------------|-------|
| discount_rules | 2.0.0 | 2025-01-15 | alice | Complete rewrite |
| discount_rules | 1.1.0 | 2024-12-10 | bob | Added tier logic |
| discount_rules | 1.0.0 | 2024-11-01 | alice | Initial version |

### Who Created What

\`\`\`sql
-- Rules by user
SELECT
    created_by,
    COUNT(*) AS rule_count,
    COUNT(DISTINCT rule_name) AS unique_rules
FROM rule_repository
GROUP BY created_by
ORDER BY rule_count DESC;
\`\`\`

## Repository Functions

### rule_save

Save a new rule or version.

\`\`\`sql
rule_save(
    rule_name TEXT,
    grl_code TEXT,
    version TEXT,
    description TEXT,
    notes TEXT
) RETURNS INT  -- rule_id
\`\`\`

**Example:**
\`\`\`sql
SELECT rule_save(
    'pricing_rules',
    'rule "BasePrice" { when true then Product.basePrice = 100; }',
    '1.0.0',
    'Pricing rules',
    'Base pricing logic'
);
\`\`\`

### rule_execute_by_name

Execute a saved rule.

\`\`\`sql
rule_execute_by_name(
    rule_name TEXT,
    input_json TEXT,
    params JSONB  -- Optional: version, tags, etc.
) RETURNS TEXT  -- Result JSON
\`\`\`

**Example:**
\`\`\`sql
SELECT rule_execute_by_name(
    'pricing_rules',
    '{"Product": {}}',
    '{"version": "1.0.0"}'::JSONB
)::jsonb;
\`\`\`

### rule_can_prove_by_name

Backward chaining with saved rules.

\`\`\`sql
rule_can_prove_by_name(
    rule_name TEXT,
    input_json TEXT,
    goal TEXT,
    params JSONB
) RETURNS BOOLEAN
\`\`\`

**Example:**
\`\`\`sql
SELECT rule_can_prove_by_name(
    'eligibility_rules',
    '{"User": {"age": 20}}',
    'User.canVote == true',
    NULL
);
-- Returns: true
\`\`\`

### rule_list

List all rules (optional: filter by status, tag).

\`\`\`sql
-- List all active rules
SELECT * FROM rule_repository
WHERE status = 'active'
ORDER BY rule_name, version DESC;

-- Custom query
SELECT rule_name, version, description, created_at
FROM rule_repository
WHERE tags @> ARRAY['production']
  AND status = 'active';
\`\`\`

### rule_delete

Delete a specific version.

\`\`\`sql
DELETE FROM rule_repository
WHERE rule_name = 'old_rule'
  AND version = '0.5.0';
\`\`\`

**⚠️ Warning:** Deleting a rule version is permanent. Consider archiving instead.

## Best Practices

### 1. Use Semantic Versioning

\`\`\`sql
-- ✅ Good: Clear version progression
v1.0.0 → v1.1.0 → v1.2.0 → v2.0.0

-- ❌ Avoid: Random versions
v1 → v123 → vFinal
\`\`\`

### 2. Document Changes in Notes

\`\`\`sql
-- ✅ Good: Descriptive notes
SELECT rule_save(
    'discount_rules',
    '...',
    '1.1.0',
    'Customer discounts',
    'Added: Senior citizen discount (10% for age 65+)'
);

-- ❌ Avoid: Empty or vague notes
SELECT rule_save('discount_rules', '...', '1.1.0', '', 'Updated');
\`\`\`

### 3. Tag for Organization

\`\`\`sql
-- ✅ Useful tags
UPDATE rule_repository SET tags = ARRAY['production', 'critical', 'financial'];

-- ❌ Over-tagging
UPDATE rule_repository SET tags = ARRAY['rule', 'business', 'logic', 'code', 'important'];
\`\`\`

### 4. Deprecate Before Deleting

\`\`\`sql
-- ✅ Gradual deprecation
UPDATE rule_repository SET status = 'deprecated' WHERE version = '1.0.0';
-- Wait 30 days...
DELETE FROM rule_repository WHERE version = '1.0.0' AND status = 'deprecated';

-- ❌ Immediate deletion
DELETE FROM rule_repository WHERE version = '1.0.0';
\`\`\`

### 5. Keep Active Versions Minimal

\`\`\`sql
-- ✅ Maintain 2-3 active versions max
SELECT COUNT(*) FROM rule_repository
WHERE rule_name = 'my_rule' AND status = 'active';
-- Result: 2 (current + previous stable)

-- Archive old versions
UPDATE rule_repository SET status = 'archived'
WHERE rule_name = 'my_rule' AND version < '2.0.0';
\`\`\`

## Common Workflows

### 1. Create and Test New Rule

\`\`\`sql
-- 1. Save development version
SELECT rule_save(
    'new_rule',
    'rule "Test" { ... }',
    '0.1.0-dev',
    'Development version',
    'Testing new logic'
);

-- 2. Test thoroughly
SELECT rule_execute_by_name('new_rule', '{"Test": {...}}', '{"version": "0.1.0-dev"}'::JSONB);

-- 3. Promote to production
SELECT rule_save(
    'new_rule',
    'rule "Test" { ... }',
    '1.0.0',
    'Production release',
    'Promoted from 0.1.0-dev after successful testing'
);

-- 4. Archive dev version
UPDATE rule_repository SET status = 'archived'
WHERE rule_name = 'new_rule' AND version = '0.1.0-dev';
\`\`\`

### 2. Update Existing Rule

\`\`\`sql
-- 1. Get current version
SELECT version, grl_code FROM rule_repository
WHERE rule_name = 'my_rule' AND status = 'active'
ORDER BY version DESC LIMIT 1;
-- Current: v1.2.0

-- 2. Save new version with changes
SELECT rule_save(
    'my_rule',
    'rule "Updated" { ... }',  -- Modified GRL
    '1.3.0',  -- Increment minor version
    'Feature enhancement',
    'Added support for international orders'
);

-- 3. Optionally deprecate old version
UPDATE rule_repository SET status = 'deprecated'
WHERE rule_name = 'my_rule' AND version = '1.2.0';
\`\`\`

### 3. Rollback to Previous Version

\`\`\`sql
-- Execute old version explicitly
SELECT rule_execute_by_name(
    'my_rule',
    '{"Order": {...}}',
    '{"version": "1.2.0"}'::JSONB  -- Use previous version
);

-- Or: Deprecate current, reactivate old
UPDATE rule_repository SET status = 'deprecated'
WHERE rule_name = 'my_rule' AND version = '1.3.0';

UPDATE rule_repository SET status = 'active'
WHERE rule_name = 'my_rule' AND version = '1.2.0';
\`\`\`

### 4. Migrate to Major Version

\`\`\`sql
-- 1. Save breaking-change version
SELECT rule_save(
    'my_rule',
    'rule "NewDesign" { ... }',
    '2.0.0',
    'Major redesign',
    'Breaking change: Complete rewrite of discount logic'
);

-- 2. Update application to use v2.0.0
-- (Update function calls to specify version)

-- 3. Deprecate v1.x versions after migration complete
UPDATE rule_repository SET status = 'deprecated'
WHERE rule_name = 'my_rule' AND version LIKE '1.%';
\`\`\`

## Monitoring and Maintenance

### Rule Usage Statistics

\`\`\`sql
-- Most executed rules (requires execution logging)
SELECT
    rule_name,
    COUNT(*) AS execution_count,
    AVG(execution_time_ms) AS avg_time_ms
FROM rule_executions
WHERE executed_at > NOW() - INTERVAL '7 days'
GROUP BY rule_name
ORDER BY execution_count DESC
LIMIT 10;
\`\`\`

### Version Distribution

\`\`\`sql
-- How many versions per rule
SELECT
    rule_name,
    COUNT(*) AS version_count,
    MAX(version) AS latest_version,
    MIN(created_at) AS first_created
FROM rule_repository
GROUP BY rule_name
ORDER BY version_count DESC;
\`\`\`

### Cleanup Old Versions

\`\`\`sql
-- Archive rules older than 1 year
UPDATE rule_repository
SET status = 'archived'
WHERE created_at < NOW() - INTERVAL '1 year'
  AND status = 'active';

-- Delete archived rules older than 2 years
DELETE FROM rule_repository
WHERE created_at < NOW() - INTERVAL '2 years'
  AND status = 'archived';
\`\`\`

## Schema Reference

### rule_repository Table

| Column | Type | Description |
|--------|------|-------------|
| `id` | INT | Primary key (rule_id) |
| `rule_name` | TEXT | Rule identifier |
| `grl_code` | TEXT | GRL source code |
| `version` | TEXT | Semantic version |
| `description` | TEXT | Short description |
| `notes` | TEXT | Change notes |
| `status` | TEXT | active/deprecated/archived |
| `tags` | TEXT[] | Custom tags |
| `created_at` | TIMESTAMP | Creation time |
| `created_by` | TEXT | Creator username |

**Constraints:**
- Unique: `(rule_name, version)`
- Default status: `'active'`
- Default created_by: `CURRENT_USER`

## Performance Tips

### 1. Index on rule_name

\`\`\`sql
-- Index automatically created on (rule_name, version)
-- Lookups by name are fast
\`\`\`

### 2. Pre-compiled Execution

Repository functions use pre-compiled rules:

\`\`\`sql
-- ✅ Fast (10-50x)
SELECT rule_execute_by_name('my_rule', '{}', NULL);

-- ❌ Slow (compiles every time)
SELECT run_rule_engine(grl_code, '{}');
\`\`\`

### 3. Limit Active Versions

Keep 2-3 active versions maximum per rule name. Archive or delete old versions.

### 4. Cache Rule IDs

\`\`\`sql
-- Application-level caching
-- Cache: rule_name → latest_version → rule_id
-- Avoid repeated lookups
\`\`\`

## What's Next?

- **[Core Functions](Core-Functions)** - API reference
- **[Forward Chaining](Forward-Chaining)** - Data-driven execution
- **[Backward Chaining](Backward-Chaining)** - Goal-driven reasoning
- **[Event Triggers](Event-Trigger-Functions)** - Auto-execute on table changes

---

**Previous**: [GRL Syntax](GRL-Syntax) | **Next**: [Event Trigger Functions](Event-Trigger-Functions) →
