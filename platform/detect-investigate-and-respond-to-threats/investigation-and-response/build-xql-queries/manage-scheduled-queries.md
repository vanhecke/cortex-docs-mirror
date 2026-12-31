# Manage scheduled queries
> Create and manage scheduled queries for recurring analysis in Cortex XSIAM.
Applies to: XSIAM
Other versions: CLOUD-PM CLOUD-RT `../../../cases-and-issues/investigation-and-response/build-xql-queries/manage-scheduled-queries.md`; CLOUD-PM CLOUD-RT `../../../cortex-cloud-xql/build-xql-queries/manage-scheduled-queries.md`; XDR `../../../reference-and-developer-docs/cortex-xdr-xql/build-xql-queries/manage-scheduled-queries.md`; XDR `../../investigate-and-respond-to-cases/build-xql-queries/manage-scheduled-queries.md`; XSIAM AGENTIX `../../../reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/manage-scheduled-queries.md`
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/manage-scheduled-queries

**Note:**
Scheduled Queries requires **View/Edit** RBAC permissions for **Scheduled Queries** (under **Investigation & Response** → **Search**). With these permissions, you can manage existing scheduled queries, including the ability to enable, disable, rename, delete, and modify execution schedules. For more information, see [Scheduled Queries permissions](../../../reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/search-permissions/scheduled-queries-permissions.md).

The **Scheduled Queries** page displays information about your scheduled and recurring queries in Cortex XSIAM. From this page, you can edit scheduled query parameters, view previous executions, disable, and remove scheduled queries. Right-click a query to see the available options.

## View executed queries

1. Select **Investigation & Response** → **Search** → **Scheduled Queries**.
2.  Locate the scheduled query for which you want to view previous executions.

    If necessary, use the **Filter** to reduce the number of queries returned.
3.  Right-click anywhere in the query row, and select **Show executed queries**.

    Cortex XSIAM filters the queries on the **Query Center**.

## Edit the query frequency

1. Select **Investigation & Response** → **Search** → **Scheduled Queries**.
2.  Locate the scheduled query that you want to edit.

    If necessary, use the **Filter** to reduce the number of queries returned.
3. Right-click anywhere in the query row and then select **Edit**.
4. Adjust the schedule settings, and then click **OK**.
