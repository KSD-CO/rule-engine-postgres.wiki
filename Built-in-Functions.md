# Built-in Functions (v1.7.0+)

Comprehensive library of 24 built-in functions for data transformation and validation in GRL rules.

## Overview

Built-in functions enable powerful data operations directly in your GRL rules without external code. Functions are pre-evaluated during rule execution via an intelligent preprocessing layer.

**Key Features:**
- ✅ 24 functions across 4 categories
- ✅ Works in `when` conditions
- ✅ Available via SQL wrapper for ad-hoc queries
- ✅ Zero performance overhead (pre-evaluated)
- ✅ Type-safe with comprehensive error handling

## Quick Example

```sql
-- Email validation in GRL
SELECT run_rule_engine(
    '{"Customer": {"email": "user@example.com", "approved": false}}',
    'rule "ValidateEmail" {
        when IsValidEmail(Customer.email) == true
        then Customer.approved = true;
    }'
);
-- Returns: {"Customer": {"email": "user@example.com", "approved": true, ...}}

-- Direct SQL usage
SELECT rule_function_call('Round', '[3.14159, 2]'::jsonb);
-- Returns: 3.14
```

---

## Date/Time Functions (5)

### DaysSince

Calculate days elapsed since a specific date.

**Syntax:** `DaysSince(date_string)`

**Arguments:**
- `date_string` (string): Date in "YYYY-MM-DD" format

**Returns:** Number of days (integer)

**Example:**
```sql
-- In GRL
SELECT run_rule_engine(
    '{"Order": {"createdAt": "2024-01-01", "isOld": false}}',
    'rule "CheckAge" {
        when DaysSince(Order.createdAt) > 90
        then Order.isOld = true;
    }'
);

-- Direct SQL
SELECT rule_function_call('DaysSince', '["2024-01-01"]'::jsonb);
-- Returns: 720 (days since Jan 1, 2024)
```

### AddDays

Add a specified number of days to a date.

**Syntax:** `AddDays(date_string, days)`

**Arguments:**
- `date_string` (string): Date in "YYYY-MM-DD" format
- `days` (number): Days to add (can be negative)

**Returns:** New date string "YYYY-MM-DD"

**Example:**
```sql
SELECT rule_function_call('AddDays', '["2024-01-01", 30]'::jsonb);
-- Returns: "2024-01-31"
```

### FormatDate

Format a date with custom format string.

**Syntax:** `FormatDate(date_string, format)`

**Arguments:**
- `date_string` (string): Date in "YYYY-MM-DD" format
- `format` (string): strftime-compatible format

**Returns:** Formatted date string

**Example:**
```sql
SELECT rule_function_call('FormatDate', '["2024-12-20", "%B %d, %Y"]'::jsonb);
-- Returns: "December 20, 2024"
```

### Now

Get current timestamp.

**Syntax:** `Now()`

**Returns:** ISO 8601 timestamp string

**Example:**
```sql
SELECT rule_function_call('Now', '[]'::jsonb);
-- Returns: "2024-12-21T10:30:45Z"
```

### Today

Get current date.

**Syntax:** `Today()`

**Returns:** Date string "YYYY-MM-DD"

**Example:**
```sql
SELECT rule_function_call('Today', '[]'::jsonb);
-- Returns: "2024-12-21"
```

---

## String Functions (8)

### IsValidEmail

Validate email address format.

**Syntax:** `IsValidEmail(email)`

**Arguments:**
- `email` (string): Email to validate

**Returns:** Boolean (true/false)

**Example:**
```sql
-- In GRL
SELECT run_rule_engine(
    '{"Customer": {"email": "user@example.com", "approved": false}}',
    'rule "ValidEmail" {
        when IsValidEmail(Customer.email) == true
        then Customer.approved = true;
    }'
);

-- Direct SQL
SELECT rule_function_call('IsValidEmail', '["user@example.com"]'::jsonb);
-- Returns: true
```

### Contains

Check if string contains substring (case-sensitive).

**Syntax:** `Contains(haystack, needle)`

**Arguments:**
- `haystack` (string): String to search in
- `needle` (string): Substring to find

**Returns:** Boolean

**Example:**
```sql
SELECT rule_function_call('Contains', '["Hello World", "World"]'::jsonb);
-- Returns: true
```

### RegexMatch

Match string against regex pattern.

**Syntax:** `RegexMatch(text, pattern)`

**Arguments:**
- `text` (string): String to match
- `pattern` (string): Regex pattern

**Returns:** Boolean

**Example:**
```sql
SELECT rule_function_call('RegexMatch', '["ABC-123", "^[A-Z]{3}-\\d{3}$"]'::jsonb);
-- Returns: true
```

### ToUpper

Convert string to uppercase.

**Syntax:** `ToUpper(text)`

**Arguments:**
- `text` (string): String to convert

**Returns:** Uppercase string

**Example:**
```sql
-- In GRL
SELECT run_rule_engine(
    '{"Product": {"category": "electronics", "isElectronics": false}}',
    'rule "CheckCategory" {
        when ToUpper(Product.category) == "ELECTRONICS"
        then Product.isElectronics = true;
    }'
);
```

### ToLower

Convert string to lowercase.

**Syntax:** `ToLower(text)`

**Returns:** Lowercase string

### Trim

Remove leading and trailing whitespace.

**Syntax:** `Trim(text)`

**Returns:** Trimmed string

**Example:**
```sql
SELECT rule_function_call('Trim', '["  hello  "]'::jsonb);
-- Returns: "hello"
```

### Length

Get string length.

**Syntax:** `Length(text)`

**Returns:** Integer length

**Example:**
```sql
SELECT run_rule_engine(
    '{"Text": {"value": "hello", "isShort": false}}',
    'rule "CheckLength" {
        when Length(Text.value) < 10
        then Text.isShort = true;
    }'
);
```

### Substring

Extract substring.

**Syntax:** `Substring(text, start, length)`

**Arguments:**
- `text` (string): Source string
- `start` (number): Starting index (0-based)
- `length` (number): Number of characters

**Returns:** Substring

**Example:**
```sql
SELECT rule_function_call('Substring', '["Hello World", 0, 5]'::jsonb);
-- Returns: "Hello"
```

---

## Math Functions (7)

### Round

Round number to specified decimal places.

**Syntax:** `Round(number, decimals)`

**Arguments:**
- `number` (number): Number to round
- `decimals` (number): Decimal places (default: 0)

**Returns:** Rounded number

**Example:**
```sql
-- In GRL
SELECT run_rule_engine(
    '{"Price": {"value": 10.567, "isRounded": false}}',
    'rule "CheckRounded" {
        when Round(Price.value, 2) == 10.57
        then Price.isRounded = true;
    }'
);

-- Direct SQL
SELECT rule_function_call('Round', '[3.14159, 2]'::jsonb);
-- Returns: 3.14
```

### Abs

Absolute value.

**Syntax:** `Abs(number)`

**Returns:** Absolute value

**Example:**
```sql
SELECT rule_function_call('Abs', '[-42.5]'::jsonb);
-- Returns: 42.5
```

### Min

Minimum of two or more numbers.

**Syntax:** `Min(n1, n2, ...)`

**Arguments:** Variable number of arguments

**Returns:** Smallest number

**Example:**
```sql
SELECT run_rule_engine(
    '{"Prices": {"p1": 10.0, "p2": 50.0, "p3": 30.0, "hasLowPrice": false}}',
    'rule "CheckMin" {
        when Min(Prices.p1, Prices.p2, Prices.p3) < 15.0
        then Prices.hasLowPrice = true;
    }'
);
```

### Max

Maximum of two or more numbers.

**Syntax:** `Max(n1, n2, ...)`

**Returns:** Largest number

### Floor

Round down to integer.

**Syntax:** `Floor(number)`

**Example:**
```sql
SELECT rule_function_call('Floor', '[42.9]'::jsonb);
-- Returns: 42
```

### Ceil

Round up to integer.

**Syntax:** `Ceil(number)`

**Example:**
```sql
SELECT rule_function_call('Ceil', '[42.1]'::jsonb);
-- Returns: 43
```

### Sqrt

Square root.

**Syntax:** `Sqrt(number)`

**Example:**
```sql
SELECT rule_function_call('Sqrt', '[100]'::jsonb);
-- Returns: 10
```

---

## JSON Functions (4)

### JsonParse

Parse JSON string to object.

**Syntax:** `JsonParse(json_string)`

**Arguments:**
- `json_string` (string): Valid JSON string

**Returns:** Parsed object

**Example:**
```sql
SELECT rule_function_call('JsonParse', '["{\"name\":\"John\"}"]'::jsonb);
-- Returns: {"name": "John"}
```

### JsonStringify

Convert object to JSON string.

**Syntax:** `JsonStringify(object)`

**Arguments:**
- `object` (object): Object to stringify

**Returns:** JSON string

### JsonGet

Get value from JSON object by path.

**Syntax:** `JsonGet(object, path)`

**Arguments:**
- `object` (object): Source object
- `path` (string): Dot-separated path (e.g., "user.address.city")

**Returns:** Value at path

**Example:**
```sql
SELECT rule_function_call('JsonGet', '[{"user": {"name": "John"}}, "user.name"]'::jsonb);
-- Returns: "John"
```

### JsonSet

Set value in JSON object by path.

**Syntax:** `JsonSet(object, path, value)`

**Arguments:**
- `object` (object): Target object
- `path` (string): Dot-separated path
- `value` (any): Value to set

**Returns:** Modified object

---

## SQL Wrapper Functions

### rule_function_call

Execute any built-in function from SQL.

**Syntax:**
```sql
rule_function_call(function_name text, args_json jsonb) RETURNS jsonb
```

**Example:**
```sql
-- Validate emails in a table
SELECT
    email,
    rule_function_call('IsValidEmail', jsonb_build_array(email))::boolean AS is_valid
FROM customers;

-- Round prices
SELECT
    product,
    rule_function_call('Round', jsonb_build_array(price * 1.08, 2))::numeric AS price_with_tax
FROM products;
```

### rule_function_list

List all available functions.

**Syntax:**
```sql
rule_function_list() RETURNS TABLE(function_name text, category text, description text)
```

**Example:**
```sql
SELECT * FROM rule_function_list() ORDER BY category, function_name;
```

---

## Usage Patterns

### Pattern 1: Data Validation

```sql
SELECT run_rule_engine(
    '{"User": {"email": "test@example.com", "age": 25, "valid": false}}',
    'rule "ValidateUser" {
        when
            IsValidEmail(User.email) == true &&
            Abs(User.age - 18) >= 0
        then
            User.valid = true;
    }'
);
```

### Pattern 2: Date-based Business Logic

```sql
SELECT run_rule_engine(
    '{"Subscription": {"startDate": "2024-01-01", "status": "active"}}',
    'rule "CheckExpiration" {
        when DaysSince(Subscription.startDate) > 365
        then Subscription.status = "expired";
    }'
);
```

### Pattern 3: Price Calculations

```sql
SELECT run_rule_engine(
    '{"Order": {"subtotal": 99.99, "taxRate": 0.08, "total": 0}}',
    'rule "CalculateTotal" {
        when Order.subtotal > 0
        then Order.total = Round(Order.subtotal * (1 + Order.taxRate), 2);
    }'
);
```

### Pattern 4: String Normalization

```sql
SELECT run_rule_engine(
    '{"Product": {"category": "ELECTRONICS", "normalized": ""}}',
    'rule "Normalize" {
        when Length(Product.category) > 0
        then Product.normalized = ToLower(Trim(Product.category));
    }'
);
```

---

## Limitations (v1.7.0)

### Not Supported

❌ **Nested function calls:**
```grl
-- NOT SUPPORTED in v1.7.0
when Contains(ToUpper(name), "ADMIN") == true
```

❌ **Complex expressions in arguments:**
```grl
-- NOT SUPPORTED in v1.7.0
when Round(price * quantity * (1 + tax), 2) > 100
```

❌ **Functions in `then` assignments:**
```grl
-- NOT SUPPORTED in v1.7.0
then Customer.email = ToLower(Customer.rawEmail);
```

### Workarounds

✅ **Use simple field references:**
```grl
when Round(Order.total, 2) == 108.00  -- OK
```

✅ **Chain rules for complex logic:**
```grl
rule "Step1" {
    when Order.subtotal > 0
    then Order.temp = Order.subtotal * 1.08;
}

rule "Step2" salience -1 {
    when Round(Order.temp, 2) > 100
    then Order.needsApproval = true;
}
```

---

## Performance Notes

- ✅ **Zero overhead**: Functions pre-evaluated before rule execution
- ✅ **No regex compilation cost**: Patterns compiled once
- ✅ **Type-safe**: All type conversions validated
- ✅ **Error handling**: Descriptive error messages

---

## Error Handling

Functions return descriptive errors for invalid inputs:

```sql
SELECT rule_function_call('Round', '["not-a-number", 2]'::jsonb);
-- ERROR: Round: first argument must be a number

SELECT rule_function_call('IsValidEmail', '[]'::jsonb);
-- ERROR: IsValidEmail requires 1 argument

SELECT rule_function_call('DaysSince', '["invalid-date"]'::jsonb);
-- ERROR: Invalid date format, expected YYYY-MM-DD
```

---

## Next Steps

- Learn about [GRL Syntax](GRL-Syntax)
- Explore [Rule Repository](Rule-Repository-Overview)
- See [Performance Tuning](Performance-Tuning)
- Read [Troubleshooting Guide](Troubleshooting)

---

**Version:** 1.7.0
**Last Updated:** December 21, 2024
