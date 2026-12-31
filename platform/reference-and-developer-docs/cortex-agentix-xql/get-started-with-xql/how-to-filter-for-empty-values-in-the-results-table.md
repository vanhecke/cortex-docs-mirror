# How to filter for empty values in the results table
> Learn how to filter empty values in XQL results in Cortex.
Applies to: XSIAM XDR AGENTIX
Other versions: CLOUD-PM CLOUD-RT `../../../cortex-cloud-xql/get-started-with-xql/how-to-filter-for-empty-values-in-the-results-table.md`
src: cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/get-started-with-xql/how-to-filter-for-empty-values-in-the-results-table, cortex-xdr/reference-and-developer-docs/cortex-xdr-xql/get-started-with-xql/how-to-filter-for-empty-values-in-the-results-table, cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/get-started-with-xql/how-to-filter-for-empty-values-in-the-results-table

When building a query, you can filter for empty values in the results table, which can include or exclude null or empty strings. In the query syntax, empty strings are represented as `""`, while null fields are represented as `null`.

*   Exclude null and empty strings using the following syntax:

[only XSIAM AGENTIX]

    ```sql
    <field_name> != null and <field_name> != ""
    ```
*   Include null or empty strings using the following syntax:

    ```sql
    <field_name> = null or <field_name> = ""
    ```

[/only]

[only XDR]

    ```programlisting
    <field_name> != null and <field_name> != ""
    ```
*   Include null or empty strings using the following syntax:

    ```programlisting
    <field_name> = null or <field_name> = ""
    ```

[/only]

[only XSIAM XDR]

**Example:**

The following example filters your endpoint data in the results table to exclude all null values and any empty strings for a user.

[/only]

[only XSIAM]

```sql
config timeframe = 90d
| dataset = endpoints
| filter endpoint_status in (CONNECTED, DISCONNECTED)
| filter user != null and user != ""
| fields user, group_names, endpoint_name
```

[/only]

[only XDR]

```programlisting
config timeframe = 90d
| dataset = endpoints
| filter endpoint_status in (CONNECTED, DISCONNECTED)
| filter user != null and user != ""
| fields user, group_names, endpoint_name
```

[/only]

[only AGENTIX]

Example

The following example filters playbook run data to exclude null values and empty strings in the `parent_playbooks` field, so that only sub-playbook runs are returned.

```sql
config timeframe = 30d
| dataset = playbook_runs
| filter playbook_status = "completed"
| filter parent_playbooks != null and parent_playbooks != ""
| fields playbook_name, parent_playbooks, run_time
```

[/only]
