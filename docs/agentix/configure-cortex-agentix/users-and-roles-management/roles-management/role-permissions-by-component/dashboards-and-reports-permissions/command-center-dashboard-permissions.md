# Command Center Dashboard permissions

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Users and roles management > Roles management > Role permissions by component > Dashboards and Reports permissions > Command Center Dashboard permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/dashboards-and-reports-permissions/command-center-dashboard-permissions
Products: cortex-agentix
Summary: Configure Cortex Command Center Dashboard access and required permissions for dashboards, cases, and playbooks in Cortex AgentiX.
Controls access to the Cortex Command Center.

For more information about these dashboards, see [Command Center reference](../../../../../detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/dashboard-reference/command-center-reference.md).

| Permission | Description | Roles Example |
| --- | --- | --- |
| None | No access to the Cortex Command Center Dashboards. |  |
| View | View access to the Cortex Center Dashboards. | Most roles should have view permission. |

**Required and recommended permissions**

As the Command Center is an aggregate view, it requires several other permissions to function correctly:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Dashboards | Enabled | Command Center requires Dashboards View as a prerequisite. Required |
| Cases & Issues | View | Case KPIs and click-through to cases require this permission. Strongly recommended. |
| Playbooks | Enabled | Playbook status widgets in the Command Center require this permission. Recommended. |
