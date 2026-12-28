---
description: Filter empty values in XQL query results in Cortex AgentiX.
tags:
  - cortex-agentix
---

# How to filter for empty values in the results table

When building a query, you can filter for empty values in the results table, which can include or exclude null or empty strings. In the query syntax, empty strings are represented as `""`, while null fields are represented as `null`.

*   Exclude null and empty strings using the following syntax:

    ```sql
    <field_name> != null and <field_name> != ""
    ```
*   Include null or empty strings using the following syntax:

    ```sql
    <field_name> = null or <field_name> = ""
    ```

Example

The following example filters playbook run data to exclude null values and empty strings in the `parent_playbooks` field, so that only sub-playbook runs are returned.

```sql
config timeframe = 30d
| dataset = playbook_runs
| filter playbook_status = "completed"
| filter parent_playbooks != null and parent_playbooks != ""
| fields playbook_name, parent_playbooks, run_time
```
