# Backward Chaining

Goal-driven reasoning using backward chaining with proof traces.

## Overview

**Backward chaining** is a goal-driven approach that works backwards from a desired conclusion to determine if it can be proven from known facts and rules.

```
Goal → Find Rules → Check Conditions → Prove Sub-goals → Success/Failure
```

## How It Works

### Reasoning Process

1. **Start with Goal**: "Can we prove X?"
2. **Find Rules**: Locate rules that conclude X
3. **Check Conditions**: Verify each rule's `when` clause
4. **Prove Sub-goals**: Recursively prove any unknowns
5. **Return Result**: TRUE if proven, FALSE otherwise

### Example

```sql
SELECT query_backward_chaining(
    'rule "CanVote" {
        when User.Age >= 18
        then User.CanVote = true;
    }',
    '{"User": {"Age": 25}}',
    'User.CanVote == true'
);
-- Returns: true
```

**Reasoning trace:**
1. Goal: Prove `User.CanVote == true`
2. Find rule: "CanVote" concludes `User.CanVote = true`
3. Check condition: `User.Age >= 18`
4. Known fact: `User.Age = 25`
5. Evaluate: `25 >= 18` → TRUE
6. Conclusion: Goal proven ✓

## Basic Usage

### Simple Eligibility Check

```sql
SELECT query_backward_chaining(
    'rule "AdultStatus" {
        when Person.age >= 18
        then Person.isAdult = true;
    }',
    '{"Person": {"age": 20}}',
    'Person.isAdult == true'
);
-- Returns: true

SELECT query_backward_chaining(
    'rule "AdultStatus" {
        when Person.age >= 18
        then Person.isAdult = true;
    }',
    '{"Person": {"age": 16}}',
    'Person.isAdult == true'
);
-- Returns: false (cannot prove)
```

### Multiple Conditions

```sql
SELECT query_backward_chaining(
    'rule "PremiumEligibility" {
        when Customer.totalSpending > 10000 && Customer.accountAge > 365
        then Customer.isPremiumEligible = true;
    }',
    '{"Customer": {"totalSpending": 15000, "accountAge": 400}}',
    'Customer.isPremiumEligible == true'
);
-- Returns: true
```

### Chained Reasoning

```sql
SELECT query_backward_chaining(
    'rule "SeniorCitizen" {
        when Person.age >= 65
        then Person.isSenior = true;
    }
    rule "SeniorDiscount" {
        when Person.isSenior == true
        then Person.qualifiesForDiscount = true;
    }',
    '{"Person": {"age": 70}}',
    'Person.qualifiesForDiscount == true'
);
-- Returns: true
```

**Reasoning:**
1. Goal: `qualifiesForDiscount == true`
2. Rule "SeniorDiscount" requires `isSenior == true`
3. Sub-goal: Prove `isSenior == true`
4. Rule "SeniorCitizen" concludes `isSenior = true` when `age >= 65`
5. Known: `age = 70`
6. Proven: `70 >= 65` → `isSenior = true` → `qualifiesForDiscount = true` ✓

## Using Repository Functions

### Save Rules

```sql
SELECT rule_save(
    'eligibility_rules',
    'rule "CanVote" {
        when User.Age >= 18
        then User.CanVote = true;
    }
    rule "CanDrink" {
        when User.Age >= 21
        then User.CanDrinkAlcohol = true;
    }
    rule "CanRetire" {
        when User.Age >= 65
        then User.CanRetire = true;
    }',
    '1.0.0',
    'User eligibility rules',
    'Initial version'
);
```

### Query with rule_can_prove_by_name

```sql
-- Can user vote?
SELECT rule_can_prove_by_name(
    'eligibility_rules',
    '{"User": {"Age": 19}}',
    'User.CanVote == true',
    NULL
);
-- Returns: true

-- Can user drink?
SELECT rule_can_prove_by_name(
    'eligibility_rules',
    '{"User": {"Age": 19}}',
    'User.CanDrinkAlcohol == true',
    NULL
);
-- Returns: false

-- Can user retire?
SELECT rule_can_prove_by_name(
    'eligibility_rules',
    '{"User": {"Age": 66}}',
    'User.CanRetire == true',
    NULL
);
-- Returns: true
```

## Proof Traces

### Get Detailed Reasoning

Use `rule_prove_with_trace_by_name()` to see how the goal was proven:

```sql
SELECT rule_prove_with_trace_by_name(
    'eligibility_rules',
    '{"User": {"Age": 25}}',
    'User.CanVote == true',
    NULL
)::jsonb;
```

**Result:**
```json
{
  "goal_proven": true,
  "rules_fired": ["CanVote"],
  "trace": [
    {
      "rule": "CanVote",
      "condition": "User.Age >= 18",
      "matched": true,
      "facts_used": {
        "User.Age": 25
      },
      "conclusion": "User.CanVote = true"
    }
  ],
  "execution_time_ms": 0.8
}
```

### Failed Proof Trace

```sql
SELECT rule_prove_with_trace_by_name(
    'eligibility_rules',
    '{"User": {"Age": 16}}',
    'User.CanVote == true',
    NULL
)::jsonb;
```

**Result:**
```json
{
  "goal_proven": false,
  "rules_fired": [],
  "trace": [
    {
      "rule": "CanVote",
      "condition": "User.Age >= 18",
      "matched": false,
      "facts_used": {
        "User.Age": 16
      },
      "reason": "Condition not satisfied: 16 >= 18"
    }
  ],
  "execution_time_ms": 0.5
}
```

## Use Cases

### 1. Permission Checks

```sql
-- Define permissions
SELECT rule_save(
    'permissions',
    'rule "AdminAccess" {
        when User.role == "admin"
        then User.canAccessAdminPanel = true;
    }
    rule "ModeratorAccess" {
        when User.role == "moderator"
        then User.canModerateContent = true;
    }
    rule "PremiumFeatures" {
        when User.subscriptionTier == "premium"
        then User.canAccessPremiumFeatures = true;
    }',
    '1.0.0',
    'Permission rules',
    'Initial version'
);

-- Check permissions
SELECT rule_can_prove_by_name(
    'permissions',
    '{"User": {"role": "admin"}}',
    'User.canAccessAdminPanel == true',
    NULL
);
-- Returns: true
```

### 2. Policy Compliance

```sql
SELECT rule_save(
    'compliance_rules',
    'rule "GDPRCompliant" {
        when Data.encrypted == true && Data.consentGiven == true
        then Data.isGDPRCompliant = true;
    }
    rule "HIPAACompliant" {
        when Data.encrypted == true && Data.auditLogEnabled == true
        then Data.isHIPAACompliant = true;
    }',
    '1.0.0',
    'Compliance validation',
    'GDPR and HIPAA rules'
);

-- Check GDPR compliance
SELECT rule_can_prove_by_name(
    'compliance_rules',
    '{"Data": {"encrypted": true, "consentGiven": true}}',
    'Data.isGDPRCompliant == true',
    NULL
);
-- Returns: true
```

### 3. Loan Approval

```sql
SELECT rule_save(
    'loan_approval',
    'rule "GoodCreditScore" {
        when Applicant.creditScore >= 700
        then Applicant.hasGoodCredit = true;
    }
    rule "StableIncome" {
        when Applicant.employmentYears >= 2 && Applicant.income > 50000
        then Applicant.hasStableIncome = true;
    }
    rule "LowDebtRatio" {
        when Applicant.debtToIncomeRatio < 0.4
        then Applicant.hasLowDebt = true;
    }
    rule "LoanApproved" {
        when Applicant.hasGoodCredit == true &&
             Applicant.hasStableIncome == true &&
             Applicant.hasLowDebt == true
        then Applicant.loanApproved = true;
    }',
    '1.0.0',
    'Loan approval rules',
    'Credit, income, and debt checks'
);

-- Check loan approval
SELECT rule_can_prove_by_name(
    'loan_approval',
    '{"Applicant": {
        "creditScore": 750,
        "employmentYears": 5,
        "income": 80000,
        "debtToIncomeRatio": 0.25
    }}',
    'Applicant.loanApproved == true',
    NULL
);
-- Returns: true (all conditions met)
```

### 4. Product Recommendations

```sql
SELECT rule_save(
    'recommendations',
    'rule "HighValueCustomer" {
        when Customer.lifetimeValue > 10000
        then Customer.isHighValue = true;
    }
    rule "FrequentBuyer" {
        when Customer.purchaseCount > 50
        then Customer.isFrequentBuyer = true;
    }
    rule "RecommendPremium" {
        when Customer.isHighValue == true && Customer.isFrequentBuyer == true
        then Customer.shouldOfferPremium = true;
    }',
    '1.0.0',
    'Product recommendation rules',
    'Premium tier recommendations'
);

-- Should we recommend premium?
SELECT rule_can_prove_by_name(
    'recommendations',
    '{"Customer": {"lifetimeValue": 15000, "purchaseCount": 75}}',
    'Customer.shouldOfferPremium == true',
    NULL
);
-- Returns: true
```

## Advanced Patterns

### 1. Hierarchical Rules

```sql
rule "IsManager" {
    when Employee.role == "manager"
    then Employee.isManager = true;
}

rule "IsExecutive" {
    when Employee.role == "executive"
    then Employee.isExecutive = true;
         Employee.isManager = true;  -- Executives are also managers
}

rule "CanApproveExpenses" {
    when Employee.isManager == true
    then Employee.canApproveExpenses = true;
}
```

### 2. Conditional Chains

```sql
rule "EligibleForBonus" {
    when Employee.performanceRating >= 4 && Employee.tenure >= 1
    then Employee.bonusEligible = true;
}

rule "BonusTier1" {
    when Employee.bonusEligible == true && Employee.performanceRating == 5
    then Employee.bonusPercent = 15;
}

rule "BonusTier2" {
    when Employee.bonusEligible == true && Employee.performanceRating == 4
    then Employee.bonusPercent = 10;
}
```

### 3. Complex Logic

```sql
rule "RiskAssessment" {
    when (Transaction.amount > 10000 || Transaction.foreignCountry == true) &&
         Customer.accountAge < 30 &&
         Customer.previousFraudClaims == 0
    then Transaction.requiresManualReview = true;
}
```

## Performance Characteristics

### Advantages

✅ **Efficient for Queries**: Only evaluates rules needed to prove goal
✅ **Early Termination**: Stops as soon as goal is proven
✅ **Targeted Reasoning**: Doesn't evaluate unrelated rules

### When to Use

- **Eligibility checks**: "Can user X do Y?"
- **Permission validation**: "Does user have access?"
- **Compliance verification**: "Is data compliant?"
- **Conditional logic gates**: "Should we proceed?"

### When NOT to Use

- **Data transformations**: Use forward chaining
- **Calculations**: Use forward chaining
- **Side effects**: Use forward chaining
- **Unknown goals**: Use forward chaining (explores all possibilities)

## Comparison: Backward vs Forward Chaining

| Aspect | Backward Chaining | Forward Chaining |
|--------|-------------------|------------------|
| **Starting Point** | Desired goal | Available data |
| **Direction** | Goal → Facts | Facts → Conclusions |
| **Evaluation** | Only relevant rules | All matching rules |
| **Result** | Boolean (proven/not) | Modified facts |
| **Use Case** | Verify, check, prove | Calculate, transform |
| **Performance** | Fast (targeted) | Slower (exhaustive) |
| **Example** | "Can user vote?" | "Apply all discounts" |
| **Function** | `query_backward_chaining()` | `run_rule_engine()` |

## Debugging Backward Chaining

### Enable Proof Traces

Always use `rule_prove_with_trace_by_name()` during development:

```sql
SELECT rule_prove_with_trace_by_name(
    'my_rules',
    '{"User": {"age": 16}}',
    'User.canVote == true',
    NULL
)::jsonb;
```

### Check Rule Coverage

Verify all paths to goal are covered:

```sql
-- Missing intermediate rule?
SELECT rule_can_prove_by_name(
    'my_rules',
    '{"A": 1}',
    'C == true',
    NULL
);
-- Returns: false

-- Check if intermediate goals can be proven
SELECT rule_can_prove_by_name('my_rules', '{"A": 1}', 'B == true', NULL);
-- Returns: false (missing rule: when A then B)
```

### Test Sub-goals Independently

```sql
-- Test each step separately
SELECT rule_can_prove_by_name('my_rules', '{"age": 70}', 'isSenior == true', NULL);
SELECT rule_can_prove_by_name('my_rules', '{"isSenior": true}', 'discount == true', NULL);
```

## Common Pitfalls

### 1. Missing Facts

```sql
-- ❌ Fact not provided
SELECT query_backward_chaining(
    'rule "Adult" { when Person.age >= 18 then Person.isAdult = true; }',
    '{"Person": {}}',  -- age is missing!
    'Person.isAdult == true'
);
-- Returns: false (cannot prove, age unknown)
```

**Fix:** Provide all required facts

### 2. Incorrect Goal Syntax

```sql
-- ❌ Wrong comparison operator
SELECT query_backward_chaining(
    'rule "Test" { when X > 5 then Y = true; }',
    '{"X": 10}',
    'Y = true'  -- Should be == not =
);
-- ERROR: Invalid goal syntax

-- ✅ Correct syntax
SELECT query_backward_chaining(
    'rule "Test" { when X > 5 then Y = true; }',
    '{"X": 10}',
    'Y == true'  -- Use == for comparison
);
```

### 3. Circular Dependencies

```sql
-- ❌ Rules reference each other
rule "A" {
    when B == true
    then A = true;
}

rule "B" {
    when A == true
    then B = true;
}

SELECT query_backward_chaining(..., 'A == true');
-- Returns: false (infinite loop detected)
```

## API Reference

### Core Functions

```sql
-- Inline GRL
query_backward_chaining(
    grl_code TEXT,
    input_json TEXT,
    goal TEXT
) RETURNS BOOLEAN

-- Repository function
rule_can_prove_by_name(
    rule_name TEXT,
    input_json TEXT,
    goal TEXT,
    params JSONB
) RETURNS BOOLEAN

-- With trace
rule_prove_with_trace_by_name(
    rule_name TEXT,
    input_json TEXT,
    goal TEXT,
    params JSONB
) RETURNS TEXT  -- JSON with proof trace
```

Full API: [Core Functions](Core-Functions)

## Examples

### Voting Eligibility

```sql
SELECT rule_can_prove_by_name(
    'eligibility_rules',
    '{"User": {"Age": 18}}',
    'User.CanVote == true',
    NULL
);
```

### Insurance Claim Approval

```sql
SELECT rule_prove_with_trace_by_name(
    'insurance_rules',
    '{"Claim": {"amount": 5000, "policyActive": true, "deductibleMet": true}}',
    'Claim.approved == true',
    NULL
)::jsonb;
```

### Access Control

```sql
SELECT rule_can_prove_by_name(
    'rbac_rules',
    '{"User": {"role": "admin"}}',
    'User.canDeleteUsers == true',
    NULL
);
```

## What's Next?

- **[Forward Chaining](Forward-Chaining)** - Data-driven rule execution
- **[GRL Syntax](GRL-Syntax)** - Rule language reference
- **[Core Functions](Core-Functions)** - API reference
- **[Performance Tuning](Performance-Tuning)** - Optimize performance

---

**Previous**: [Forward Chaining](Forward-Chaining) | **Next**: [GRL Syntax](GRL-Syntax) →
