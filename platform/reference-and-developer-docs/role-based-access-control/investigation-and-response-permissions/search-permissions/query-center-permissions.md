# Query Center permissions
> Manage access to write, run, and export XQL queries in Cortex.
Applies to: XSIAM XDR AGENTIX
Other versions: XDR `../search-permissions-1/query-center-permissions.md`
src: cortex-xsiam/reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/search-permissions/query-center-permissions, cortex-xdr/reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/search-permissions/query-center-permissions, cortex-agentix/configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/investigation-and-response-permissions/query-center-permissions

Controls access to the Query Center (under **Investigation & Response** → **Search**), which is the primary interface for writing, executing, and managing XQL queries in Cortex. It is the core investigation tool that enables security analysts to search across all ingested data using a powerful query language. Key capabilities:

* Write and execute XQL queries against any ingested dataset.
* View query execution history and results.
* Export query results

[only XSIAM XDR]

**Warning:**
### Caution

Access to the Query Center is strictly governed by Scope-Based Access Control (SBAC). Even if users have View/Edit permissions, they will only see data returned from the endpoint groups or log sources defined in their specific role scope.

[/only]

[only AGENTIX]

**Warning:**
Access to the Query Center is strictly governed by Scope-Based Access Control (SBAC). Even if users have View/Edit permissions, they will only see data returned from the log sources defined in their specific role scope.

[/only]

[only XSIAM AGENTIX]

For more information, see [Overview of the Query Center](../../../../detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/overview-of-the-query-center.md).

[/only]

[only XDR]

For more information, see Overview of the Query Center.

[/only]

| Permission | Description | Roles Example |
|---|---|---|
| None | The Query Center and XQL Search are hidden and inaccessible. | |
| View | Read-only access to the Query Center. Users can view manual query history and individual execution results but cannot run new queries. | Most viewer-type roles. |
| View/Edit | Full read and write access for running queries, canceling active queries, and deleting execution results. | Most analyst roles. |

**Required and recommended permissions**

To make the most of the Query Center capabilities, consider adding the following permissions:

[only XSIAM XDR]

| Permission | Permission Level | Reason |
|---|---|---|
| Scheduled Queries | View/Edit | Required to create new scheduled queries (requires View/Edit for both Query Center and Scheduled Queries). |
| Dashboards | Enabled | Strongly recommended for the analyst to take an XQL query and **Save to Dashboard** to create a visual monitoring widget. |
| Reports | View/Edit | Recommended if the analyst needs to turn a search result into a scheduled PDF report for management. |
| Query Library | Enabled with checkboxes selected | Recommended to view saved queries. |
| Dataset Access | N/a | Ensure the role's Data Scope includes the necessary pro-datasets (e.g., Cloud, Network, Endpoint) or the user will receive "No Results Found" even with a perfect query. |

[/only]

[only AGENTIX]

| Permission | Permission Level | Reason |
|---|---|---|
| Scheduled Queries | View/Edit | Required to create new scheduled queries (requires View/Edit for both Query Center and Scheduled Queries). |
| Dashboards | Enabled | Strongly recommended for the analyst to take an XQL query and **Save to Dashboard** to create a visual monitoring widget. |
| Reports | View/Edit | Recommended if the analyst needs to turn a search result into a scheduled PDF report for management. |
| Query Library | Enabled with checkboxes selected | Recommended to view saved queries. |
| Dataset Access | N/a | Ensure the role's Data Scope includes the necessary pro-datasets (e.g., Cloud, Network) or the user will receive "No Results Found" even with a perfect query. |

**Playbook permissions**

[/only]
