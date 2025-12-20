# GRL Syntax Reference

Complete reference for Grule Rule Language (GRL) syntax.

## Overview

**GRL (Grule Rule Language)** is a domain-specific language for writing business rules. It uses a simple, readable syntax similar to Drools.

## Rule Structure

### Basic Syntax

\`\`\`
rule "RuleName" {
    salience <priority>;
    when
        <condition>
    then
        <action>;
}
\`\`\`

### Example

\`\`\`sql
SELECT run_rule_engine(
    'rule "VolumeDiscount" {
        salience 10;
        when
            Customer.orderTotal > 1000
        then
            Customer.discountPercent = 10;
            Customer.discountReason = "Volume discount applied";
    }',
    '{"Customer": {"orderTotal": 2500}}'
)::jsonb;
\`\`\`

## Components

### 1. Rule Name

Every rule must have a unique name:

\`\`\`
rule "MyRuleName" {
    ...
}
\`\`\`

**Naming conventions:**
- Use descriptive names: `"ApplyVolumeDiscount"`, `"CheckInventory"`
- Avoid special characters except underscore and hyphen
- Names are case-sensitive

### 2. Salience (Optional)

Controls execution priority. Higher salience = higher priority.

\`\`\`
rule "HighPriority" {
    salience 100;  // Runs first
    when ...
    then ...
}

rule "LowPriority" {
    salience 10;  // Runs after
    when ...
    then ...
}
\`\`\`

**Default salience:** 0

### 3. When Clause (Condition)

Specifies when the rule should fire.

\`\`\`
when
    <expression>
\`\`\`

**Examples:**
\`\`\`
when Order.total > 100
when Customer.vipStatus == true
when Product.stock < 10 && Product.onSale == false
when User.age >= 18 && User.country == "US"
\`\`\`

### 4. Then Clause (Action)

Specifies what happens when the rule fires.

\`\`\`
then
    <assignment>;
    <assignment>;
\`\`\`

**Examples:**
\`\`\`
then
    Order.discount = 10;
    Order.discountApplied = true;
\`\`\`

## Data Types

### Numbers

\`\`\`
when Order.total > 1000        // Integer
when Product.price >= 99.99    // Float
when Quantity == 5             // Exact match
\`\`\`

### Strings

\`\`\`
when Customer.name == "Alice"
when Product.category == "Electronics"
when Order.status != "cancelled"
\`\`\`

### Booleans

\`\`\`
when Customer.isVIP == true
when Order.isPaid == false
when Product.inStock != false
\`\`\`

### Nil (Null)

\`\`\`
when Customer.phone != nil     // Has phone number
when Order.discount == nil     // No discount set
\`\`\`

## Operators

### Comparison Operators

| Operator | Description | Example |
|----------|-------------|---------|
| \`==\` | Equal | \`X == 5\` |
| \`!=\` | Not equal | \`X != 0\` |
| \`>\` | Greater than | \`X > 100\` |
| \`>=\` | Greater or equal | \`X >= 18\` |
| \`<\` | Less than | \`X < 10\` |
| \`<=\` | Less or equal | \`X <= 1000\` |

### Logical Operators

| Operator | Description | Example |
|----------|-------------|---------|
| \`&&\` | AND | \`X > 5 && Y < 10\` |
| \`\|\|\` | OR | \`X == 1 \|\| Y == 2\` |
| \`!\` | NOT | \`!isActive\` |

### Arithmetic Operators

| Operator | Description | Example |
|----------|-------------|---------|
| \`+\` | Addition | \`total + tax\` |
| \`-\` | Subtraction | \`total - discount\` |
| \`*\` | Multiplication | \`price * quantity\` |
| \`/\` | Division | \`total / count\` |
| \`%\` | Modulo | \`value % 10\` |

### String Operators

\`\`\`
// Concatenation
Customer.fullName = Customer.firstName + " " + Customer.lastName;

// Comparison
when Product.name == "Widget"
\`\`\`

## Expressions

### Simple Expressions

\`\`\`
when X > 5
when Name == "Alice"
when isActive == true
\`\`\`

### Complex Expressions

\`\`\`
when (X > 5 && Y < 10) || (Z == 0)
when Order.total > 1000 && Customer.vipStatus == true && Order.discount == nil
\`\`\`

### Parentheses for Precedence

\`\`\`
when (X + Y) * Z > 100
when (isActive && isPremium) || isAdmin
\`\`\`

## Field Access

### Dot Notation

Access nested fields using dot notation:

\`\`\`
Customer.name
Order.items.0.price
User.address.zipCode
\`\`\`

### Arrays (Limited Support)

\`\`\`
// Access first element
Order.items.0.quantity

// Note: Array iteration not supported in current version
\`\`\`

## Assignments

### Simple Assignment

\`\`\`
then
    Order.discount = 10;
    Customer.status = "premium";
    Product.inStock = false;
\`\`\`

### Calculated Assignment

\`\`\`
then
    Order.tax = Order.subtotal * 0.08;
    Order.total = Order.subtotal + Order.tax - Order.discount;
    Customer.fullName = Customer.firstName + " " + Customer.lastName;
\`\`\`

### Conditional Assignment (Ternary)

\`\`\`
then
    Order.shipping = Order.total > 100 ? 0 : 10;
    Customer.tier = Customer.spending > 10000 ? "gold" : "silver";
\`\`\`

## Built-in Functions

### String Functions

\`\`\`
// ToUpper - Convert to uppercase
Customer.displayName = Customer.name.ToUpper();

// ToLower - Convert to lowercase  
Email.normalized = Email.address.ToLower();

// Trim - Remove whitespace
Product.cleanName = Product.name.Trim();
\`\`\`

### Math Functions (Limited)

\`\`\`
// Basic arithmetic
Order.total = Order.subtotal * 1.08;  // Add 8% tax
Discount.amount = Price.original * (Discount.percent / 100);
\`\`\`

### Type Checking

\`\`\`
// Check for nil
when Customer.email != nil
when Order.discount == nil
\`\`\`

## Multiple Rules

### Define Multiple Rules

\`\`\`
rule "Rule1" {
    salience 20;
    when X > 5
    then Y = 1;
}

rule "Rule2" {
    salience 10;
    when Y == 1
    then Z = 2;
}
\`\`\`

**Execution order:** Rule1 → Rule2 (by salience)

### Rule Chaining

Rules can trigger other rules:

\`\`\`
rule "DetectHighValue" {
    salience 30;
    when Order.total > 1000
    then Order.tier = "premium";
}

rule "ApplyPremiumBenefits" {
    salience 20;
    when Order.tier == "premium"
    then Order.freeShipping = true;
}
\`\`\`

## Common Patterns

### 1. Tiered Logic

\`\`\`
rule "TierPlatinum" {
    salience 30;
    when Customer.spending > 50000
    then Customer.tier = "platinum";
}

rule "TierGold" {
    salience 20;
    when Customer.spending > 10000 && Customer.tier == nil
    then Customer.tier = "gold";
}

rule "TierSilver" {
    salience 10;
    when Customer.spending > 1000 && Customer.tier == nil
    then Customer.tier = "silver";
}
\`\`\`

### 2. Guard Conditions

\`\`\`
rule "ApplyDiscountOnce" {
    when Order.total > 100 && Order.discountApplied == nil
    then Order.discount = 10;
         Order.discountApplied = true;  // Prevent re-execution
}
\`\`\`

### 3. Multi-Step Calculations

\`\`\`
rule "CalculateSubtotal" {
    salience 30;
    when Order.quantity != nil && Order.pricePerUnit != nil
    then Order.subtotal = Order.quantity * Order.pricePerUnit;
}

rule "CalculateTax" {
    salience 20;
    when Order.subtotal != nil
    then Order.tax = Order.subtotal * 0.08;
}

rule "CalculateTotal" {
    salience 10;
    when Order.subtotal != nil && Order.tax != nil
    then Order.total = Order.subtotal + Order.tax;
}
\`\`\`

### 4. Conditional Flags

\`\`\`
rule "FlagHighRisk" {
    when Transaction.amount > 10000 && Customer.accountAge < 30
    then Transaction.requiresReview = true;
         Transaction.riskLevel = "high";
}
\`\`\`

## Limitations and Gotchas

### 1. No Loops or Iteration

\`\`\`
// ❌ NOT supported
for (item in Order.items) { ... }

// ✅ Use multiple rules or pre-process in SQL
\`\`\`

### 2. Limited Function Support

Only basic string and math functions are available. Complex functions should be done in SQL before rule execution.

### 3. No Variable Declarations

\`\`\`
// ❌ Cannot declare new variables
var temp = X + Y;

// ✅ Assign to fact fields
Customer.tempValue = X + Y;
\`\`\`

### 4. Case-Sensitive Field Names

\`\`\`
Customer.Name    // Different from
Customer.name    // these are different fields
\`\`\`

### 5. Type Coercion

\`\`\`
// ❌ May cause issues
when StringField == 123  // Comparing string to number

// ✅ Keep types consistent
when NumericField == 123
when StringField == "123"
\`\`\`

## Best Practices

### 1. Use Descriptive Rule Names

\`\`\`
// ✅ Good
rule "ApplyVolumeDiscountForOrdersOver1000" { ... }

// ❌ Avoid
rule "Rule1" { ... }
\`\`\`

### 2. Set Appropriate Salience

\`\`\`
// ✅ Explicit priorities
rule "ValidateInput" { salience 100; ... }
rule "ProcessData" { salience 50; ... }
rule "FormatOutput" { salience 10; ... }
\`\`\`

### 3. Guard Against Infinite Loops

\`\`\`
// ❌ Can loop infinitely
rule "Increment" {
    when X < 100
    then X = X + 1;  // Condition still true after execution!
}

// ✅ Use guard flag
rule "IncrementOnce" {
    when X < 100 && X_incremented == nil
    then X = X + 1;
         X_incremented = true;
}
\`\`\`

### 4. Check for Nil

\`\`\`
// ✅ Always check for nil before operations
rule "SafeCalculation" {
    when Order.subtotal != nil && Order.tax != nil
    then Order.total = Order.subtotal + Order.tax;
}
\`\`\`

### 5. Keep Rules Focused

\`\`\`
// ✅ One responsibility per rule
rule "CalculateTax" {
    when Order.subtotal != nil
    then Order.tax = Order.subtotal * 0.08;
}

rule "CalculateShipping" {
    when Order.subtotal != nil
    then Order.shipping = 10;
}
\`\`\`

## Syntax Examples

### Complete Rule

\`\`\`sql
SELECT run_rule_engine(
    'rule "CompleteExample" {
        salience 50;
        when
            Customer.orderTotal > 1000 &&
            Customer.vipStatus == true &&
            Order.discount == nil
        then
            Order.discount = Customer.orderTotal * 0.15;
            Order.discountReason = "VIP customer volume discount";
            Order.discountApplied = true;
            Customer.totalSavings = Customer.totalSavings + Order.discount;
    }',
    '{
        "Customer": {
            "orderTotal": 2500,
            "vipStatus": true,
            "totalSavings": 0
        },
        "Order": {}
    }'
)::jsonb;
\`\`\`

### Multiple Rules

\`\`\`sql
SELECT run_rule_engine(
    'rule "DetectPremium" {
        salience 30;
        when Customer.lifetimeValue > 10000
        then Customer.tier = "premium";
    }
    
    rule "PremiumDiscount" {
        salience 20;
        when Customer.tier == "premium"
        then Order.discountPercent = 15;
    }
    
    rule "ApplyDiscount" {
        salience 10;
        when Order.discountPercent != nil
        then Order.discountAmount = Order.total * (Order.discountPercent / 100);
             Order.finalAmount = Order.total - Order.discountAmount;
    }',
    '{
        "Customer": {"lifetimeValue": 15000},
        "Order": {"total": 200}
    }'
)::jsonb;
\`\`\`

## What's Next?

- **[Forward Chaining](Forward-Chaining)** - Data-driven execution
- **[Backward Chaining](Backward-Chaining)** - Goal-driven reasoning
- **[Core Functions](Core-Functions)** - API reference
- **[Quick Start](Quick-Start)** - Hands-on tutorial

---

**Previous**: [Backward Chaining](Backward-Chaining) | **Next**: [Rule Repository Overview](Rule-Repository-Overview) →
