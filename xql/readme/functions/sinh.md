# sinh

Use the `sinh()` function to calculate the hyperbolic sine of a numeric value.

## Syntax

```sql
sinh(<number>)
```

## Parameters

| Name     | Type           | Required | Description                                                                             |
| -------- | -------------- | -------- | --------------------------------------------------------------------------------------- |
| `number` | integer, float | Yes      | The numeric value for which to calculate the hyperbolic sine. Any real number is valid. |

## Returns

**Type**: float

**Description**: The `sinh()` function returns the hyperbolic sine of the input value. If the input is `null`, the function returns `null`.

## Usage notes

* **Input type**: XQL doesn't support NaN or infinite values as input and these value types also can not be returned.
* **Valid Input Range**: The `sinh()` function accepts any real number as input.
* **Null Handling**: If the input expression is `null`, the function returns `null`.
* **Symmetry**: The function is odd, meaning `sinh(-x) = -sinh(x)`.
* **Identity Value**: `sinh(0)` always returns `0.0`.
* **Definition**: The hyperbolic sine is defined as `(e^x - e^(-x)) / 2`.
* **Overflow**: For very large input values, the result may overflow to infinity.
* **Common Use Cases**: This function is typically used within the `alter` stage for mathematical modeling, catenary curve calculations, and scientific computations.

## Examples

### Example 1: Calculate hyperbolic sine of literal values

**Goal**: Calculate the hyperbolic sine for specific numeric literals to verify known mathematical results.

**XQL code**:

```sql
dataset = xdr_data
| limit 1
| alter result1 = sinh(0), result2 = sinh(1), result3 = sinh(-1)
| fields result1, result2, result3
```

**Explanation**: `sinh(0)` returns `0.0`. `sinh(1)` returns approximately `1.1752`, and `sinh(-1)` returns approximately `-1.1752`, demonstrating the odd symmetry of the function.

**Output**:

| RESULT1 | RESULT2 | RESULT3  |
| ------- | ------- | -------- |
| 0.0     | 1.17520 | -1.17520 |

### Example 2: Calculate hyperbolic sine from a field value

**Goal**: Calculate the hyperbolic sine of values stored in a dataset field.

**XQL code**:

```sql
config timeframe = 1d
| dataset = sample_xql_raw
| alter sinh_result = sinh(duration_seconds)
| fields event_id, duration_seconds, sinh_result
| limit 3
```

**Explanation**: This query computes the hyperbolic sine for each value in the `duration_seconds` field. No filtering is needed since `sinh()` accepts any real number.

**Output**:

| EVENT\_ID | DURATION\_SECONDS | SINH\_RESULT |
| --------- | ----------------- | ------------ |
| 101       | 0.0               | 0.0          |
| 102       | 1.0               | 1.17520      |
| 103       | 2.0               | 3.62686      |

### Example 3: Verify relationship between sinh and asinh

**Goal**: Demonstrate that `asinh()` is the inverse of `sinh()` by applying both functions sequentially.

**XQL code**:

```sql
config timeframe = 1d
| dataset = sample_xql_raw
| alter sinh_val = sinh(duration_seconds)
| alter asinh_sinh_val = asinh(sinh_val)
| fields event_id, duration_seconds, sinh_val, asinh_sinh_val
| limit 3
```

**Explanation**: This query first computes `sinh()` of `duration_seconds`, then applies `asinh()` to the result. The final value should match the original `duration_seconds`, confirming the inverse relationship.

**Output**:

| EVENT\_ID | DURATION\_SECONDS | SINH\_VAL | ASINH\_SINH\_VAL |
| --------- | ----------------- | --------- | ---------------- |
| 101       | 1.0               | 1.17520   | 1.0              |
| 102       | 2.0               | 3.62686   | 2.0              |
| 103       | 3.0               | 10.01787  | 3.0              |

## Related articles

* **Stages**: [`alter`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/alter), [`fields`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/fields), [`limit`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/limit)
* **Functions**: [`asinh()`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/asinh), [`cosh()`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/cosh), [`tanh()`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/tanh)
* **Datasets**: [`sample_xql_raw`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XQL-Schema-Reference-Guide/Introduction), [`xdr_data`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XQL-Schema-Reference-Guide/Introduction)
* **XQL recipes**: [XQL Recipes](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/XQL-Recipes)
