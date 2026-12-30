# Query Library permissions

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Users and roles management > Roles management > Role permissions by component > Investigation and Response permissions > Query Library permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/investigation-and-response-permissions/query-library-permissions
Products: cortex-agentix
Summary: Configure Query Library permissions for saving, sharing, reusing, running, and scheduling XQL queries in Cortex AgentiX.
Controls access to the Query Library, which is a repository of saved XQL queries within Cortex AgentiX. It allows users to save, organize, share, and reuse XQL queries across the team. Key capabilities include:

* Browse, search, and filter saved queries by name, labels, and type
* Save new queries from XQL Search results
* Share queries with specific users or make them public

Users can primarily access Query Library from **Investigation & Response** → **Search** → **XQL Search**, and select the **Query Library** tab.

> **Note:** ### Note
>
> **Note:** Users must have at least View permission in **Query Center** to access the **Query Library** from **Query Center**.
>
> **Note:** If you want to execute and schedule queries from the Query Library, you also need View/Edit permission in the **Query Center**.

Cortex AgentiX enforces least-privileged per-object access by allowing you to manage access for individual instances of Saved Queries. For more information, see [Manage access to objects.](../../../manage-access-to-objects.md)

- Enabled: **Create Queries:** Users can edit, delete, and share queries.
- Enabled: **Edit Public Queries**: Adds the ability to edit and delete public/shared queries created by other users.
- Disabled: No access to the **Query Library**. — 

**Required and recommended permissions**

- Query Center: View: The XQL Search page (where the Query Library lives) requires this permission. Without it, users cannot access the page. Required.
- Query Center: View/Edit. Required if users want to run and schedule queries.
- Dataset Access: N/a — Required. Queries reference specific datasets. Without dataset access, queries will return errors or empty results.
- Dashboards: Enabled — Strongly recommended for users to take a query from the Library and instantly turn it into a Dashboard widget for persistent monitoring.
- Reports: Enabled — Recommended for users who need to link a Library query to a scheduled report (e.g., a weekly "Top 10 Blocked IPs" report).
