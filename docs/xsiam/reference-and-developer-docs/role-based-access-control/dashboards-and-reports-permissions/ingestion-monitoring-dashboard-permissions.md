# Ingestion Monitoring dashboard permissions

Path: Cortex XSIAM Documentation > Reference and developer docs > Role-Based Access Control > Dashboards and Reports permissions > Ingestion Monitoring dashboard permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/role-based-access-control/dashboards-and-reports-permissions/ingestion-monitoring-dashboard-permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/dashboards-and-reports-permissions/ingestion-monitoring-dashboard-permissions
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam
Summary: Manage access to Cortex XSIAM data ingestion monitoring dashboards.

Access to the Data Ingestion Dashboard, which provides an overview of data ingestion by product and vendor:

* Daily quota consumption: Tracking used data limits against the organization's allowance.
* Data ingestion rates: Visualizing the velocity of incoming data.
* Source Health: Ensuring that various data sources and products are communicating correctly with Cortex XSIAM.

| Permission | Description | Roles Example |
| --- | --- | --- |
| None | No access to the Data Ingestion Dashboard. |  |
| View | Read-only access to the Data Ingestion Dashboard. | Most roles should have view permission. |

### Required and recommended permissions

To effectively utilize the ingestion monitoring tools, consider these dependencies:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Dashboards | Enabled | Required to access the dashboard. |
| Query Center | View | Recommended for deeper analysis of ingestion data through XQL queries. |
