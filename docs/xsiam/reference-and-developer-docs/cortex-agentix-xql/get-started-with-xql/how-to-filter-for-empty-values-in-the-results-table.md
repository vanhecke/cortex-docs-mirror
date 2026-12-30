# How to filter for empty values in the results table

Path: Cortex XSIAM Documentation > Reference and developer docs > Cortex XSIAM XQL > Get started with XQL > How to filter for empty values in the results table
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/get-started-with-xql/how-to-filter-for-empty-values-in-the-results-table
Products: cortex-xsiam
Summary: Learn how to filter empty values in XQL results in Cortex XSIAM.
When building a query, you can filter for empty values in the results table, which can include or exclude null or empty strings. In the query syntax, empty strings are represented as `""`, while null fields are represented as `null`.

*   Exclude null and empty strings using the following syntax:

    ```sql
    <field_name> != null and <field_name> != ""
    ```
*   Include null or empty strings using the following syntax:

    ```sql
    <field_name> = null or <field_name> = ""
    ```

**Example:**

The following example filters your endpoint data in the results table to exclude all null values and any empty strings for a user.

```sql
config timeframe = 90d
| dataset = endpoints
| filter endpoint_status in (CONNECTED, DISCONNECTED)
| filter user != null and user != ""
| fields user, group_names, endpoint_name
```
