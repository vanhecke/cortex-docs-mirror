# acosh

Use the `acosh()` function to calculate the inverse hyperbolic cosine of a numeric value.

## Syntax

```sql
acosh(<number>)
```

## Parameters

| Name     | Type           | Required | Description                                                                  |
| -------- | -------------- | -------- | ---------------------------------------------------------------------------- |
| `number` | integer, float | Yes      | The numeric value to evaluate. The value must be greater than or equal to 1. |

## Returns

**Type**: float

**Description**: The `acosh()` function returns the inverse hyperbolic cosine of the input value. If the input is `null` or less than 1, the function returns `null`.

## Usage notes

* **Input type**: XQL doesn't support NaN or infinite values as input and these value types also can not be returned.
* **Valid Input Range**: The input `number` must be greater than or equal to 1 (x ≥ 1). Mathematically, the inverse hyperbolic cosine is only defined for values in this range.
* **Out of Range Behavior**: If the input is less than 1, the function returns `null`.
* **Null Handling**: If the input expression is `null`, the function returns `null`.
* **Common Use Cases**: This function is typically used within the `alter` stage to create new fields containing the calculated results. It is useful in mathematical modeling, signal processing, and scientific computations.
* **Identity Value**: `acosh(1)` always returns `0.0`, since `cosh(0) = 1`.

## Examples

### Example 1: Calculate inverse hyperbolic cosine of literal values

**Goal**: Calculate the inverse hyperbolic cosine for specific numeric literals to verify known mathematical results.

**XQL code**:

```sql
dataset = xdr_data
| limit 1
| alter result1 = acosh(1), result2 = acosh(2), result3 = acosh(10)
| fields result1, result2, result3
```

**Explanation**: You use `acosh()` on three different literal values. The function calculates the inverse hyperbolic cosine for each. `acosh(1)` returns `0.0` because `cosh(0) = 1`. `acosh(2)` returns approximately `1.317`, and `acosh(10)` returns approximately `2.993`.

**Output**:

| RESULT1 | RESULT2 | RESULT3 |
| ------- | ------- | ------- |
| 0.0     | 1.31696 | 2.99322 |

### Example 2: Calculate inverse hyperbolic cosine from a field value

**Goal**: Calculate the inverse hyperbolic cosine of values stored in a specific field, ensuring they are within the valid mathematical range.

**XQL code**:

```sql
config timeframe = 1d
| dataset = sample_xql_raw
| filter numeric_value >= 1
| alter acosh_result = acosh(numeric_value)
| fields event_id, numeric_value, acosh_result
| limit 3
```

**Explanation**: This query first filters the dataset to ensure `numeric_value` contains only values greater than or equal to 1, avoiding mathematically invalid inputs. It then computes the inverse hyperbolic cosine for each value using `acosh()` in the `alter` stage and stores the result in `acosh_result`. For example, the inverse hyperbolic cosine of `1.0` evaluates to `0.0`.

**Output**:

| EVENT\_ID | NUMERIC\_VALUE | ACOSH\_RESULT |
| --------- | -------------- | ------------- |
| 101       | 1.0            | 0.0           |
| 102       | 1.54308        | 1.0           |
| 103       | 3.76219        | 2.0           |

### Example 3: Apply inverse hyperbolic cosine to a calculated expression

**Goal**: Compute the inverse hyperbolic cosine of a derived value by first transforming a field to ensure it falls within the valid input range.

**XQL code**:

```sql
config timeframe = 1d
| dataset = sample_xql_raw
| alter adjusted_value = add(1, abs(duration_seconds))
| alter acosh_adjusted = acosh(adjusted_value)
| fields event_id, duration_seconds, adjusted_value, acosh_adjusted
| limit 3
```

**Explanation**: Since `acosh()` requires input values of 1 or greater, this query first creates `adjusted_value` by adding 1 to the absolute value of `duration_seconds`, guaranteeing the result is always ≥ 1. The `acosh()` function is then applied to this adjusted value.

**Output**:

| EVENT\_ID | DURATION\_SECONDS | ADJUSTED\_VALUE | ACOSH\_ADJUSTED |
| --------- | ----------------- | --------------- | --------------- |
| 101       | 1.5               | 2.5             | 1.56680         |
| 102       | 0.8               | 1.8             | 1.19205         |
| 103       | 10.2              | 11.2            | 3.10746         |

## Related articles

* **Stages**: [`alter`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/alter), [`filter`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/filter), [`fields`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/fields), [`limit`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/limit)
* **Functions**: [`cosh()`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/cosh), [`asinh()`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/asinh), [`atanh()`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/atanh)
* **Datasets**: [`sample_xql_raw`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XQL-Schema-Reference-Guide/Introduction), [`xdr_data`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XQL-Schema-Reference-Guide/Introduction)
* **XQL recipes**: [XQL Recipes](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/XQL-Recipes)
