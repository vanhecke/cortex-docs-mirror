# min\_by

Use the `min_by()` function to return the value of one expression corresponding to the minimum value of another expression within a group.

## Syntax

```sql
min_by(<return_expression>, <sort_expression>)
```

## Parameters

| Name                | Type                              | Required | Description                                                                                                                                            |
| ------------------- | --------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `return_expression` | any                               | Yes      | The expression whose value is returned. This is the value you want to retrieve.                                                                        |
| `sort_expression`   | integer, float, string, timestamp | Yes      | The expression used to determine the minimum. The row with the lowest value of this expression determines which `return_expression` value is returned. |

## Returns

**Type**: Same as `return_expression` type

**Description**: The `min_by()` function returns the value of `return_expression` from the row where `sort_expression` has its minimum value within the group. If the input is `null`, the function may skip null values.

## Usage notes

* **Input type**: XQL doesn't support NaN or infinite values as input and these value types also can not be returned.
* **Aggregation Function**: `min_by()` is an aggregation function and must be used with the `comp` stage or within a grouping context.
* **Null Handling**: Rows where `sort_expression` is `null` are typically ignored when determining the minimum.
* **Tie Breaking**: If multiple rows share the same minimum `sort_expression` value, the function returns the `return_expression` value from one of those rows (the specific row is not guaranteed).
* **Relationship to max\_by()**: The `min_by()` function is the counterpart of `max_by()`, which returns the value corresponding to the maximum.
* **Common Use Cases**: This function is used to find associated values at the point of minimum, such as finding the user with the lowest score, the timestamp of the earliest event, or the source of the smallest transaction.

## Examples

### Example 1: Find the event with the lowest numeric value

**Goal**: Retrieve the event ID associated with the minimum numeric value in the dataset.

**XQL code**:

```sql
config timeframe = 1d
| dataset = sample_xql_raw
| comp min_event = min_by(event_id, numeric_value)
| fields min_event
```

**Explanation**: The `min_by()` function finds the row with the lowest `numeric_value` and returns the corresponding `event_id`. This is useful for identifying which event had the minimum value.

**Output**:

| MIN\_EVENT |
| ---------- |
| 104        |

### Example 2: Find the earliest event details per category

**Goal**: For each event category, find the event ID of the earliest event.

**XQL code**:

```sql
config timeframe = 1d
| dataset = sample_xql_raw
| comp earliest_event = min_by(event_id, _time) by event_type
| fields event_type, earliest_event
| limit 3
```

**Explanation**: This query groups records by `event_type` and for each group, returns the `event_id` of the row with the earliest `_time` value. This identifies the first event in each category.

**Output**:

| EVENT\_TYPE | EARLIEST\_EVENT |
| ----------- | --------------- |
| login       | 101             |
| logout      | 103             |
| error       | 105             |

### Example 3: Find the source with the shortest duration

**Goal**: Identify which source host had the shortest duration event.

**XQL code**:

```sql
config timeframe = 1d
| dataset = sample_xql_raw
| comp shortest_source = min_by(source_name, duration_seconds)
| fields shortest_source
```

**Explanation**: The `min_by()` function finds the row with the lowest `duration_seconds` and returns the corresponding `source_name`, identifying which source experienced the shortest event.

**Output**:

| SHORTEST\_SOURCE |
| ---------------- |
| server-01        |

## Related articles

* **Stages**: [`comp`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/comp), [`fields`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/fields), [`limit`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/limit)
* **Functions**: [`max_by()`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/max_by), [`least()`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/least), [`first()`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/first), [`last()`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/last)
* **Datasets**: [`sample_xql_raw`](https://docs-cortex.paloaltonetworks.com/r/Cortex-XQL-Schema-Reference-Guide/Introduction)
* **XQL recipes**: [XQL Recipes](https://docs-cortex.paloaltonetworks.com/r/Cortex-XSIAM/Cortex-XSIAM-3.x-Documentation/XQL-Recipes)
