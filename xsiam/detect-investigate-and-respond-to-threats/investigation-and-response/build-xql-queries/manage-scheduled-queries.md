---
description: Create and manage scheduled queries for recurring analysis in Cortex XSIAM.
tags:
  - cortex-xsiam
---

# Manage scheduled queries

{% hint style="warning" %}
#### Prerequisite

Scheduled Queries requires **View/Edit** RBAC permissions for **Scheduled Queries** (under **Investigation & Response** → **Search**). With these permissions, you can manage existing scheduled queries, including the ability to enable, disable, rename, delete, and modify execution schedules. For more information, see [Scheduled Queries permissions](../../../reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/search-permissions/scheduled-queries-permissions).
{% endhint %}

The **Scheduled Queries** page displays information about your scheduled and recurring queries in Cortex XSIAM. From this page, you can edit scheduled query parameters, view previous executions, disable, and remove scheduled queries. Right-click a query to see the available options.

<details>

<summary>View executed queries</summary>

1. Select **Investigation & Response** → **Search** → **Scheduled Queries**.
2.  Locate the scheduled query for which you want to view previous executions.

    If necessary, use the **Filter** to reduce the number of queries returned.
3.  Right-click anywhere in the query row, and select **Show executed queries**.

    Cortex XSIAM filters the queries on the **Query Center**.

</details>

<details>

<summary>Edit the query frequency</summary>

1. Select **Investigation & Response** → **Search** → **Scheduled Queries**.
2.  Locate the scheduled query that you want to edit.

    If necessary, use the **Filter** to reduce the number of queries returned.
3. Right-click anywhere in the query row and then select **Edit**.
4. Adjust the schedule settings, and then click **OK**.

</details>
