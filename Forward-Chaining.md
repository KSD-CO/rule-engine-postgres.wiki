# Forward Chaining

Event-driven rule execution using forward chaining.

## Overview

**Forward chaining** is a data-driven approach where rules fire automatically when their conditions match the current facts. The engine repeatedly evaluates all rules until no more rules can fire (fixed point).

```
Data → Match Conditions → Execute Actions → Update Facts → Repeat
```

## How It Works

### Execution Cycle

1. **Load Facts**: Start with initial data
2. **Match Rules**: Find all rules whose `when` conditions are satisfied
3. **Select Rule**: Choose highest salience rule
4. **Execute Action**: Run the `then` clause
5. **Update Facts**: Modify the fact base
6. **Repeat**: Go to step 2 until no rules match

### Example

```sql
SELECT run_rule_engine(
    'rule "HighValue" {
        salience 10;
        when Order.total > 1000
        then Order.priority = "high";
             Order.discount = 100;
    }
    rule "ApplyShipping" {
        salience 5;
        when Order.priority == "high"
        then Order.shipping = "express";
    }',
    '{"Order": {"total": 1500}}'
)::jsonb;
```

**Execution trace:**
1. Initial facts: `{"Order": {"total": 1500}}`
2. Rule "HighValue" matches (`total > 1000`)
   - Execute: Set `priority = "high"`, `discount = 100`
   - Facts: `{"Order": {"total": 1500, "priority": "high", "discount": 100}}`
3. Rule "ApplyShipping" matches (`priority == "high"`)
   - Execute: Set `shipping = "express"`
   - Facts: `{"Order": {"total": 1500, "priority": "high", "discount": 100, "shipping": "express"}}`
4. No more rules match → Done

**Result:**
```json
{
  "Order": {
    "total": 1500,
    "priority": "high",
    "discount": 100,
    "shipping": "express"
  }
}
```

## Basic Concepts

### Rules

A rule consists of:
- **Name**: Unique identifier
- **Salience**: Priority (higher = execute first)
- **When**: Condition to match
- **Then**: Action to execute

```
rule "RuleName" {
    salience 10;
    when <condition>
    then <action>;
}
```

### Facts

Facts are JSON objects representing the current state:

```json
{
  "Customer": {
    "id": 123,
    "orderTotal": 2500,
    "loyaltyPoints": 1000
  },
  "Order": {
    "id": 456,
    "total": 2500
  }
}
```

### Salience

Controls execution order. Higher salience = higher priority.

```sql
rule "CheckStock" {
    salience 100;  -- Runs first
    when Product.stock < 10
    then Order.status = "backorder";
}

rule "ApplyDiscount" {
    salience 10;  -- Runs after CheckStock
    when Order.total > 100
    then Order.discount = 10;
}
```

**Default salience:** 0

## Common Patterns

### 1. Cascading Rules

Rules trigger other rules:

```sql
SELECT run_rule_engine(
    'rule "DetectHighValue" {
        salience 30;
        when Order.total > 1000
        then Order.tier = "premium";
    }
    rule "PremiumBenefits" {
        salience 20;
        when Order.tier == "premium"
        then Order.freeShipping = true;
             Order.prioritySupport = true;
    }
    rule "LoyaltyBonus" {
        salience 10;
        when Order.tier == "premium"
        then Customer.bonusPoints = 100;
    }',
    '{"Order": {"total": 1500}, "Customer": {}}'
)::jsonb;
```

**Result:**
```json
{
  "Order": {
    "total": 1500,
    "tier": "premium",
    "freeShipping": true,
    "prioritySupport": true
  },
  "Customer": {
    "bonusPoints": 100
  }
}
```

### 2. Tiered Discounts

```sql
SELECT run_rule_engine(
    'rule "MegaDiscount" {
        salience 30;
        when Order.total > 5000
        then Order.discountPercent = 20;
    }
    rule "LargeDiscount" {
        salience 20;
        when Order.total > 1000 && Order.discountPercent == nil
        then Order.discountPercent = 10;
    }
    rule "SmallDiscount" {
        salience 10;
        when Order.total > 100 && Order.discountPercent == nil
        then Order.discountPercent = 5;
    }
    rule "ApplyDiscount" {
        salience 1;
        when Order.discountPercent != nil
        then Order.discountAmount = Order.total * (Order.discountPercent / 100);
             Order.finalAmount = Order.total - Order.discountAmount;
    }',
    '{"Order": {"total": 1200}}'
)::jsonb;
```

**Result:**
```json
{
  "Order": {
    "total": 1200,
    "discountPercent": 10,
    "discountAmount": 120,
    "finalAmount": 1080
  }
}
```

### 3. Business Rule Validation

```sql
SELECT run_rule_engine(
    'rule "CheckAge" {
        salience 100;
        when User.age < 18
        then User.canPurchaseAlcohol = false;
             User.validationError = "Must be 18+ to purchase alcohol";
    }
    rule "CheckInventory" {
        salience 90;
        when Product.stock == 0
        then Order.rejected = true;
             Order.rejectionReason = "Product out of stock";
    }
    rule "CheckCreditLimit" {
        salience 80;
        when Order.total > Customer.creditLimit
        then Order.rejected = true;
             Order.rejectionReason = "Exceeds credit limit";
    }',
    '{"User": {"age": 16}, "Product": {"stock": 10}, "Order": {"total": 500}, "Customer": {"creditLimit": 1000}}'
)::jsonb;
```

### 4. Complex Calculations

```sql
SELECT run_rule_engine(
    'rule "CalculateSubtotal" {
        salience 40;
        when Order.items != nil
        then Order.subtotal = Order.quantity * Order.pricePerUnit;
    }
    rule "CalculateTax" {
        salience 30;
        when Order.subtotal != nil
        then Order.tax = Order.subtotal * 0.08;
    }
    rule "CalculateShipping" {
        salience 20;
        when Order.subtotal != nil
        then Order.shipping = Order.subtotal > 100 ? 0 : 10;
    }
    rule "CalculateTotal" {
        salience 10;
        when Order.subtotal != nil && Order.tax != nil && Order.shipping != nil
        then Order.total = Order.subtotal + Order.tax + Order.shipping;
    }',
    '{"Order": {"quantity": 3, "pricePerUnit": 45.00, "items": true}}'
)::jsonb;
```

**Result:**
```json
{
  "Order": {
    "quantity": 3,
    "pricePerUnit": 45.00,
    "items": true,
    "subtotal": 135.00,
    "tax": 10.80,
    "shipping": 0,
    "total": 145.80
  }
}
```

## Advanced Techniques

### 1. Conditional Execution with Guards

```sql
rule "ApplyVIPDiscount" {
    when Customer.vipStatus == true && Order.total > 500
    then Order.discount = Order.total * 0.15;
}

rule "ApplyStandardDiscount" {
    when Customer.vipStatus == false && Order.total > 500
    then Order.discount = Order.total * 0.05;
}
```

### 2. Multiple Fact Types

```sql
SELECT run_rule_engine(
    'rule "LinkOrderToCustomer" {
        salience 50;
        when Customer.id != nil && Order.customerId == Customer.id
        then Order.customerName = Customer.name;
             Order.customerTier = Customer.tier;
    }
    rule "TierDiscount" {
        salience 40;
        when Order.customerTier == "gold"
        then Order.discount = 15;
    }',
    '{"Customer": {"id": 123, "name": "Alice", "tier": "gold"}, "Order": {"customerId": 123, "total": 200}}'
)::jsonb;
```

### 3. Using Nil Checks

```sql
rule "SetDefault" {
    when Order.status == nil
    then Order.status = "pending";
}

rule "ProcessPending" {
    when Order.status == "pending" && Order.paymentReceived == true
    then Order.status = "confirmed";
}
```

### 4. Arithmetic and String Operations

```sql
rule "FormatCustomerName" {
    when Customer.firstName != nil && Customer.lastName != nil
    then Customer.fullName = Customer.firstName + " " + Customer.lastName;
}

rule "CalculateDiscountedPrice" {
    when Product.price != nil && Product.discountPercent != nil
    then Product.discountedPrice = Product.price * (1 - Product.discountPercent / 100);
}
```

## Execution Modes

### 1. Direct Execution (run_rule_engine)

Execute inline GRL code:

```sql
SELECT run_rule_engine(
    'rule "Test" { when true then X = 1; }',
    '{}'
)::jsonb;
```

**Use case:** Testing, one-off executions

### 2. Repository Execution (rule_execute_by_name)

Execute pre-saved rules:

```sql
-- Save rule once
SELECT rule_save(
    'discount_rules',
    'rule "VolumeDiscount" { when Order.total > 1000 then Order.discount = 10; }',
    '1.0.0',
    'Discount rules',
    'Initial version'
);

-- Execute many times (fast)
SELECT rule_execute_by_name(
    'discount_rules',
    '{"Order": {"total": 1500}}',
    NULL
)::jsonb;
```

**Use case:** Production workloads (10-50x faster)

### 3. Event Triggers (Automatic Execution)

Auto-execute on table changes:

```sql
-- Create trigger
SELECT rule_trigger_create(
    'order_discount_trigger',
    'orders',
    'discount_rules',
    'INSERT'
);

-- Insert triggers automatic rule execution
INSERT INTO orders (customer_id, total_amount)
VALUES (123, 1500);
-- Rule executes automatically, sets discount
```

**Use case:** Real-time data processing

See [Event Trigger Functions](Event-Trigger-Functions) for full guide.

## Performance Optimization

### 1. Use Salience to Control Execution Order

```sql
-- Expensive rules run last
rule "FastCheck" {
    salience 100;  -- Run first
    when Order.total < 10
    then Order.rejected = true;
}

rule "ExpensiveValidation" {
    salience 10;  -- Run after fast checks
    when Order.total >= 10
    then /* complex logic */;
}
```

### 2. Minimize Rule Complexity

**❌ Complex monolithic rule:**
```sql
rule "ProcessOrder" {
    when Order.total > 0
    then /* 100+ lines of logic */;
}
```

**✅ Split into focused rules:**
```sql
rule "CalculateTax" {
    salience 20;
    when Order.total > 0
    then Order.tax = Order.total * 0.08;
}

rule "CalculateShipping" {
    salience 10;
    when Order.total > 0
    then Order.shipping = 10;
}
```

### 3. Use Repository Functions

```sql
-- ❌ Slow: Compiles on every call
SELECT run_rule_engine(grl_code, input);

-- ✅ Fast: Pre-compiled
SELECT rule_execute_by_name('my_rule', input, NULL);
```

**Performance:** 10-50x faster for repeated executions.

## Debugging

### Print Current Facts

```sql
rule "Debug" {
    salience 1000;  -- Run first
    when true
    then DebugLog = "Current facts logged";
}
```

### Trace Rule Execution

Enable logging to track which rules fire:

```sql
-- Create execution log
CREATE TABLE rule_execution_trace (
    id SERIAL PRIMARY KEY,
    rule_name TEXT,
    fired_at TIMESTAMP DEFAULT NOW()
);

-- Modify rules to log execution
rule "MyRule" {
    when Order.total > 100
    then Order.discount = 10;
         /* Log execution via external webhook or trigger */
}
```

### Test Individual Rules

```sql
-- Test rule with minimal input
SELECT run_rule_engine(
    'rule "TestDiscount" {
        when Order.total > 100
        then Order.discount = 10;
    }',
    '{"Order": {"total": 150}}'
)::jsonb;
```

## Common Pitfalls

### 1. Infinite Loops

**❌ Rule modifies condition it depends on:**
```sql
rule "InfiniteLoop" {
    when X < 100
    then X = X + 1;  -- Condition still true, fires again!
}
```

**✅ Use guard conditions:**
```sql
rule "IncrementOnce" {
    when X < 100 && X_incremented == nil
    then X = X + 1;
         X_incremented = true;
}
```

### 2. Salience Conflicts

```sql
-- Both rules have same salience - execution order undefined
rule "Rule1" {
    salience 10;
    when X > 5
    then Y = 1;
}

rule "Rule2" {
    salience 10;  -- Same priority!
    when X > 5
    then Y = 2;  -- Which runs first?
}
```

**Fix:** Use distinct salience values

### 3. Nil Handling

```sql
-- ❌ Crashes if field doesn't exist
rule "BadRule" {
    when Order.discount > 0  -- Error if discount is nil
    then Order.finalAmount = Order.total - Order.discount;
}

-- ✅ Check for nil first
rule "GoodRule" {
    when Order.discount != nil && Order.discount > 0
    then Order.finalAmount = Order.total - Order.discount;
}
```

## Comparison: Forward vs Backward Chaining

| Aspect | Forward Chaining | Backward Chaining |
|--------|------------------|-------------------|
| **Approach** | Data-driven | Goal-driven |
| **Direction** | Facts → Conclusions | Goal → Facts |
| **Use Case** | Calculate, transform data | Check eligibility, prove goals |
| **Performance** | Evaluates all matching rules | Stops when goal proven |
| **Example** | Apply discounts, calc totals | "Can user vote?" |
| **Function** | `run_rule_engine()` | `query_backward_chaining()` |

See [Backward Chaining](Backward-Chaining) for goal-driven reasoning.

## Examples

See [Quick Start](Quick-Start) for hands-on examples.

## API Reference

- `run_rule_engine(grl_code, input_json)` - Execute inline GRL
- `rule_execute_by_name(rule_name, input_json, params)` - Execute saved rule
- `rule_save(name, grl, version, description, notes)` - Save rule to repository

Full API: [Core Functions](Core-Functions), [Repository Functions](Repository-Functions)

## What's Next?

- **[Backward Chaining](Backward-Chaining)** - Goal-driven reasoning
- **[GRL Syntax](GRL-Syntax)** - Rule language reference
- **[Event Triggers](Event-Trigger-Functions)** - Automatic rule execution
- **[Performance Tuning](Performance-Tuning)** - Optimize rule performance

---

**Previous**: [Configuration](Configuration) | **Next**: [Backward Chaining](Backward-Chaining) →
