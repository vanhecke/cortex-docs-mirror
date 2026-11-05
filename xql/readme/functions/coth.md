# coth

Use the `coth()` function to calculate the hyperbolic cotangent of a numeric value. The hyperbolic cotangent is the reciprocal of the hyperbolic tangent function.

## Syntax

```sql
coth(<number>)
```

## Parameters

| Name     | Type           | Required | Description                                                                                    |
| -------- | -------------- | -------- | ---------------------------------------------------------------------------------------------- |
| `number` | integer, float | Yes      | The numeric value for which to calculate the hyperbolic cotangent. The value must not be zero. |

## Returns

**Type**: float

**Description**: The `coth()` function returns the hyperbolic cotangent of the input value, which is equivalent to `cosh(x) / sinh(x)` or `1 / tanh(x)`. If the input is `null`, the function returns `null`.

## Usage notes

* **Input type**: XQL doesn't support NaN or infinite values as input and these value types also can not be returned.
* **Valid Input Range**: The `coth()` function accepts any real number except zero, where the hyperbolic cotangent is undefined.
* **Undefined at Zero**: `coth(0)` is undefined and returns `infinity`, `NaN`, or `null`.
* **Null Handling**: If the input expression is `null`, the function returns `null`.
* **Asymptotic Behavior**: As `x` approaches positive infinity, `coth(x)` approaches `1.0`. As `x` approaches negative infinity, `coth(x)` approaches `-1.0`.
* **Symmetry**: The function is odd, meaning `coth(-x) = -coth(x)`.
* **Common Use Cases**: This function is typically used within the `alter` stage for mathematical modeling, heat transfer calculations, and scientific computations.

## Examples

### Example 1: Calculate hyperbolic cotangent of literal values

**Goal**: Calculate the hyperbolic cotangent for specific numeric literals to verify known mathematical results.

**XQL code**:

```sql
dataset = xdr_data
| limit 1
| alter result1 = coth(1), result2 = coth(2), result3 = coth(-1)
| fields result1, result2, result3
```

**Explanation**: You use `coth()` on three different literal values. `coth(1)` returns approximately `1.3130`, `coth(2)` returns approximately `1.0373`, and `coth(-1)` returns approximately `-1.3130`, demonstrating the odd symmetry of the function.

**Output**:

| RESULT1 | RESULT2 | RESULT3  |
| ------- | ------- | -------- |
| 1.31304 | 1.03731 | -1.31304 |

### Example 2: Calculate hyperbolic cotangent from a field value

**Goal**: Calculate the hyperbolic cotangent of values stored in a dataset field, filtering out zero values.

**XQL code**:

```sql
config timeframe = 1d
| dataset = sample_xql_raw
| filter numeric_value != 0
| alter coth_result = coth(numeric_value)
| fields event_id, numeric_value, coth_result
| limit 3
```

**Explanation**: This query filters out zero values (where hyperbolic cotangent is undefined), then computes the hyperbolic cotangent for each remaining value in the `numeric_value` field.

**Output**:

| EVENT\_ID | NUMERIC\_VALUE | COTH\_RESULT |
| --------- | -------------- | ------------ |
| 101       | 0.5            | 2.16396      |
| 102       | 1.0            | 1.31304      |
| 103       | 3.0            | 1.00497      |

### Example 3: Verify coth as reciprocal of tanh

**Goal**: Demonstrate that `coth(x)` equals `1 / tanh(x)` by computing both and comparing.

**XQL code**:

```sql
config timeframe = 1d
| dataset = sample_xql_raw
| filter numeric_value != 0
| alter coth_val = coth(numeric_value)
| alter reciprocal_tanh = divide(1, tanh(numeric_value))
| fields event_id, numeric_value, coth_val, reciprocal_tanh
| limit 3
```

**Explanation**: This query computes both `coth(numeric_value)` and `1 / tanh(numeric_value)` to verify they produce the same result, confirming the mathematical identity `coth(x) = 1 / tanh(x)`.

**Output**:

| EVENT\_ID | NUMERIC\_VALUE | COTH\_VAL | RECIPROCAL\_TANH |
| --------- | -------------- | --------- | ---------------- |
| 101       | 0.5            | 2.16396   | 2.16396          |
| 102       | 1.0            | 1.31304   | 1.31304          |
| 103       | 3.0            | 1.00497   | 1.00497          |

## Related articles

* **Stages**: [`alter`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/alter), [`filter`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/filter), [`fields`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/fields), [`limit`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/limit)
* **Functions**: [`tanh()`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/tanh), [`cosh()`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/cosh), [`sinh()`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/sinh), [`cot()`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/cot)
* **Datasets**: [`sample_xql_raw`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XQL-Schema-Reference-Guide/Introduction), [`xdr_data`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XQL-Schema-Reference-Guide/Introduction)
* **XQL recipes**: [XQL Recipes](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/XQL-Recipes)
