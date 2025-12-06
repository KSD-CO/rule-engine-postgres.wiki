# Quick Start - 5 Minutes

Get started with rule-engine-postgres in 5 minutes.

## Step 1: Install Extension

See [Installation Guide](Installation-Guide) for detailed instructions.

```bash
# Quick install
curl -fsSL https://raw.githubusercontent.com/KSD-CO/rule-engine-postgres/main/quick-install.sh | bash
```

## Step 2: Enable Extension

```sql
CREATE EXTENSION rule_engine_postgre_extensions;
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
);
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

## What's Next?

- [Rule Repository Overview](Rule-Repository-Overview) - Learn about versioning
- [Forward Chaining](Forward-Chaining) - Deep dive into forward chaining
- [Backward Chaining](Backward-Chaining) - Goal-driven reasoning
- [Use Cases](Use-Case-ECommerce) - Real-world examples

---

**Previous**: [Installation Guide](Installation-Guide) | **Next**: [Rule Repository Overview](Rule-Repository-Overview) →
