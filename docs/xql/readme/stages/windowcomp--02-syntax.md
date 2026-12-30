# windowcomp

Path: Cortex XQL Command Reference > Stages > windowcomp
Source: https://cortex-docs.paloaltonetworks.com/xql-command-reference-guide/readme/stages/windowcomp
Products: cortex-xsiam, cortex-xdr
Part: 2 of 3
## Syntax

```sql
windowcomp <function>(<field>) [by <partition_field1> [, <partition_field2>, ...]] [sort [asc|desc] <sort_field1> [, [asc|desc] <sort_field2>, ...]] [between <lower> [and <upper>] [frame_type=rows|range]] [as <alias>]
```

### Alternative syntax (using `over()` clause)

Some navigation functions (`first_value`, `last_value`, `lag`) support an alternative SQL-like syntax:

```sql
windowcomp <function>(<field>) as <alias> over(partition by <partition_field> order by <sort_field> [asc|desc])
```

## Parameters

**`function`**
- Type: function
- Required: Yes
- Description: The window function to apply (for example, `avg`, `count`, `sum`, `max`, `min`, `median`, `rank`, `row_number`, `first_value`, `last_value`, `lag`, `stddev_population`, `stddev_sample`).

**`field`**
- Type: string
- Required: Depends
- Description: The field to compute over. Required for most functions; optional for `count()` (counts all rows when omitted) and not used by `rank()` or `row_number()`.

**`by`**
- Type: clause
- Required: No
- Description: Partition-by clause that divides the input rows into independent partitions over which the window function is evaluated. Accepts one or more `partition_field` values separated by commas. If the `by` clause is omitted, all rows in the result set are treated as a single partition. Equivalent to SQL `PARTITION BY`.

**`sort`**
- Type: clause
- Required: No
- Description: Sort/order-by clause that defines the ordering of rows within each partition. Accepts one or more `sort_field` values, each optionally prefixed with `asc` (ascending, default) or `desc` (descending). This clause is optional for aggregate functions but required for ranking functions (`rank`, `row_number`, `dense_rank`) and navigation functions (`first_value`, `last_value`, `lag`). When `sort` is present without a `between` clause, the default window frame `between null and 0` is applied.

**`between` window frame clause**
- Type: clause
- Required: No
- Description: Defines a sliding or fixed window frame relative to the current row using the syntax `between <lower> and <upper> [frame_type=rows\

**`partition_field`**
- Type: string
- Required: No
- Description: One or more fields used to partition the data into distinct groups (equivalent to SQL `PARTITION BY`). The `by` clause breaks up the input field rows into separate partitions, over which the `windowcomp` function is independently evaluated. Multiple partition fields are allowed. If omitted, all rows in the input table comprise a single partition.

**`sort_field`**
- Type: string
- Required: No
- Description: One or more fields that define how rows are ordered within a partition as either ascending (`asc`) or descending (`desc`). Defaults to ascending. This clause is optional in most situations, but is required for navigation functions (`first_value`, `last_value`, `lag`) and the `rank()` function.

**`lower`**
- Type: integer or `null`
- Required: No
- Description: Lower bound of the window frame. `0` = current row, negative integer = rows before the current row, `null` = unbounded (start of partition). If only a start number is defined (without an end), only a negative number is allowed. If both start and end are defined, the end number must be greater than the start number. Numbering functions and the `lag` function cannot be used with the window frame clause. If `sort` is included but the window frame clause is not, the default frame `between null and 0` is used.

**`upper`**
- Type: integer or `null`
- Required: No
- Description: Upper bound of the window frame. `0` = current row, positive integer = rows after the current row, `null` = unbounded (end of partition). The upper boundary must be greater than the lower boundary when both are specified.

**`frame_type`**
- Type: `rows` or `range`
- Required: No
- Description: Defines the type of window frame. **`rows`** (default): Computes the window frame based on physical offsets from the current row (for example, include two rows before and after the current row). To apply the default, nothing needs to be added to the syntax. **`range`**: Computes the window frame based on a logical range of rows around the current row, based on the current row's sort key value. The provided range value is added or subtracted to the current row's key value to define a starting or ending range boundary. When using `range` with start or end numeric nonzero boundaries, exactly one numeric-type sort field is required. When `frame_type=range` is set, the `sort` clause must be included; otherwise, only `between null and null` is supported.

**`alias`**
- Type: string
- Required: No
- Description: An optional name for the resulting computed field, assigned using the `as` clause. If omitted, a default name is generated. When the new field name already exists in the schema, the existing field is replaced with the new computed values.

## Returns

The `windowcomp` stage returns the original dataset with all rows preserved, plus one additional column containing the result of the window function. Each row receives the computed value based on its position within the defined window frame and partition.

## Usage notes

* **Row preservation**: Unlike the `comp` stage, `windowcomp` does not collapse or reduce rows. Every original row is retained, and the computed value is appended as a new field.
* **One function per stage**: Only one function can be defined per field within a single `windowcomp` stage. To compute multiple window functions, chain multiple `windowcomp` stages.
* **Default window frame**: If no `between` clause is specified and a `sort` clause is present, the default frame is from the start of the partition to the current row (`between null and 0`). If no `sort` clause is specified, the default window encompasses the entire partition.
* **Sort requirement**: The `sort` clause is mandatory for ranking functions (`rank`, `row_number`) and is critical when defining a window using the `between` clause.
* **Null handling**: NULL values are generally ignored in aggregate computations (`avg`, `sum`, `count` with a field, `min`, `max`, etc.).
* **Partitioning**: If no `by` clause is specified, the window spans the entire result set as a single partition.
* **Between clause**: The `between` clause defines a sliding or fixed window frame relative to the current row. Use negative numbers for preceding rows, `0` for the current row, positive numbers for following rows, and `null` for unbounded boundaries.
* **Performance**: Window computations can be resource-intensive on large datasets. Consider filtering data before applying `windowcomp` to improve performance.

## Supported functions

The following functions are supported within the `windowcomp` stage:

### Aggregate functions

| Function | Description |
| --- | --- |
| `avg(<field>)` | Calculate the average value of a numeric field over the window. |
| `count([<field>])` | Count the number of rows (or non-null values of a field) over the window. |
| `max(<field>)` | Return the maximum value of a field over the window. |
| `min(<field>)` | Return the minimum value of a field over the window. |
| `median(<field>)` | Return the median value of a numeric field over the window. |
| `sum(<field>)` | Compute the sum of a numeric field over the window. |

### Statistical functions

| Function | Description |
| --- | --- |
| `stddev_population(<field>)` | Compute the population standard deviation of a numeric field over the window. |
| `stddev_sample(<field>)` | Compute the sample standard deviation of a numeric field over the window (uses Bessel's correction with N-1 denominator). |

### Ranking functions

| Function | Description |
| --- | --- |
| `rank()` | Assign a rank to each row within a partition. Tied values receive the same rank, and subsequent ranks have gaps. |
| `row_number()` | Assign a unique sequential integer to each row within a partition, starting at 1. |
| `dense_rank()` | Assign a rank to each row within a partition. Tied values receive the same rank, and subsequent ranks have no gaps. |

### Navigation functions

| Function | Description |
| --- | --- |
| `first_value(<field>)` | Return the value of a field from the first row in the window frame. |
| `last_value(<field>)` | Return the value of a field from the last row in the window frame. |
| `lag(<field>)` | Return the value of a field from the previous row in the partition (based on sort order). |
| `latest(<field>)` | Retrieve the single chronologically latest value for a field within the window. |

