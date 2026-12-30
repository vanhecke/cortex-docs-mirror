# Manage scheduled queries

Path: Cortex XDR Documentation > Detect, investigate, and respond to threats > Investigate and respond to cases > Build XQL queries > Manage scheduled queries
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/build-xql-queries/manage-scheduled-queries
Products: cortex-xdr
Summary: Learn how to manage your scheduled and recurring queries.
> **Note:** Scheduled Queries requires **View/Edit** RBAC permissions for **Scheduled Queries** (under **Investigation & Response** → **Search**). With these permissions, you can manage existing scheduled queries, including the ability to enable, disable, rename, delete, and modify execution schedules. For more information, see [Scheduled Queries permissions](../../../reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/search-permissions/scheduled-queries-permissions.md).

The **Scheduled Queries** page displays information about your scheduled and recurring queries. From this page, you can edit scheduled query parameters, view previous executions, disable, and remove scheduled queries. Right-click a query to see the available options.

## View executed queries

1. Select **Investigation & Response** → **Search** → **Scheduled Queries**.
2.  Locate the scheduled query for which you want to view previous executions.

    If necessary, use the **Filter** to reduce the number of queries returned.
3.  Right-click anywhere in the query row, and select **Show executed queries**.

    Cortex XDR filters the queries on the **Query Center**.

## Edit the query frequency

1. Select **Investigation & Response** → **Search** → **Scheduled Queries**.
2.  Locate the scheduled query that you want to edit.

    If necessary, use the **Filter** to reduce the number of queries returned.
3. Right-click anywhere in the query row and then select **Edit**.
4. Adjust the schedule settings, and then click **OK**.
