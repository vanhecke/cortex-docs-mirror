# Command Center Dashboard permissions

Path: Cortex XDR Documentation > Reference and developer docs > Role-Based Access Control > Dashboards and Reports permissions > Command Center Dashboard permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/dashboards-and-reports-permissions/command-center-dashboard-permissions
Products: cortex-xdr
Summary: Configure permissions for Command Center dashboards.
Controls access to Cortex Cloud Command Center.

For more information about these dashboards, see Command Center dashboards.

| Permission | Description | Roles Example |
| --- | --- | --- |
| None | No access to the Cortex Cloud Command Center Dashboards. |  |
| View | View access to the Cortex Cloud Center Dashboards. | Most roles should have view permission. |

### Required and recommended permissions

As the Command Center is an aggregate view, it requires several other permissions to function correctly:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Dashboards | Enabled | Command Center requires Dashboards View as a prerequisite. Required |
| Cases & Issues | View | Case KPIs and click-through to cases require this permission. Strongly recommended. |
| Agent Administrations | View | Endpoint KPIs and click-through to endpoints require this permission. Strongly recommended. |
| Playbooks | Enabled | Playbook status widgets in the Command Center require this permission. Recommended. |
| Ingestion Monitoring | View | Data ingestion KPIs in Command Center require this permission. Recommended. |
