# Overview of the Query Center

Path: Cortex XSIAM Documentation > Reference and developer docs > Cortex XSIAM XQL > Build XQL queries > Overview of the Query Center
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/overview-of-the-query-center
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/build-xql-queries/overview-of-the-query-center
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/cortex-xdr-xql/build-xql-queries/overview-of-the-query-center
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/overview-of-the-query-center
Applies to: Cortex XSIAM, Cortex XDR, Cortex AgentiX
Products: cortex-xsiam
Summary: View in-progress and completed queries in Query Center in Cortex XSIAM.

> **Note:** Query Center requires **View/Edit** RBAC permissions for **Query Center** (under **Investigation & Response** → **Search**).

The **Query Center** displays information about all queries that were run on the tenant, and the queries that are currently **In Progress**. The **Query Center** displays the following tabs:

*   **Query History**

    View and manage all completed Cortex Query Language (XQL) and Graph Search queries. On this tab you can view query results, re-run and adjust queries, and schedule when a query runs. You can also see details of cancelled queries, including the query type and source, and the name of the user who cancelled the query.
*   **Active Queries**

    View and manage all queries that are currently **In Progress** on the tenant. You can view details about a running query, including the user who ran the query, the context from which it ran, the source of the query, and the amount of time that the query has been running. From this tab you can also cancel active queries.

> **Note:** - Very short queries might not be listed.
> - You cannot cancel correlation queries.
> **Note:** - The default retention period for historic queries is aligned with issue retention.
