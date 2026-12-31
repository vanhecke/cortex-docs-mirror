# Command Center Dashboard permissions
> Manage access to Cortex Command Center dashboards and their security metrics.
Applies to: XSIAM XDR AGENTIX
src: cortex-xsiam/reference-and-developer-docs/role-based-access-control/dashboards-and-reports-permissions/command-center-dashboard-permissions, cortex-xdr/reference-and-developer-docs/role-based-access-control/dashboards-and-reports-permissions/command-center-dashboard-permissions, cortex-agentix/configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/dashboards-and-reports-permissions/command-center-dashboard-permissions

[only XSIAM]

Controls access to XSIAM Command Center and Cortex Command Center.

[/only]

[only AGENTIX]

Controls access to the Cortex Command Center.

[/only]

[only XSIAM AGENTIX]

For more information about these dashboards, see [Command Center reference](../../../detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/dashboard-reference/command-center-reference.md).

[/only]

[only XSIAM]

| Permission | Description | Roles Example |
|---|---|---|
| None | No access to the XSIAM Command Center and Cortex Command Center Dashboards. | |
| View | View access to XSIAM Command Center and Cortex Center Dashboards. | Most roles should have view permission. |

[/only]

[only XDR]

Controls access to Cortex Cloud Command Center.

For more information about these dashboards, see [Command Center dashboards](../../../detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/dashboard-reference/command-center-reference.md).

[/only]

[only XDR AGENTIX]

| Permission | Description | Roles Example |
|---|---|---|
| None | No access to the Cortex Command Center Dashboards. | |
| View | View access to the Cortex Center Dashboards. | Most roles should have view permission. |

[/only]

### Required and recommended permissions

As the Command Center is an aggregate view, it requires several other permissions to function correctly:

[only XSIAM XDR]

| Permission | Permission Level | Reason |
|---|---|---|
| Dashboards | Enabled | Command Center requires Dashboards View as a prerequisite. Required |
| Cases & Issues | View | Case KPIs and click-through to cases require this permission. Strongly recommended. |
| Agent Administrations | View | Endpoint KPIs and click-through to endpoints require this permission. Strongly recommended. |
| Playbooks | Enabled | Playbook status widgets in the Command Center require this permission. Recommended. |
| Ingestion Monitoring | View | Data ingestion KPIs in Command Center require this permission. Recommended. |

[/only]

[only AGENTIX]

| Permission | Permission Level | Reason |
|---|---|---|
| Dashboards | Enabled | Command Center requires Dashboards View as a prerequisite. Required |
| Cases & Issues | View | Case KPIs and click-through to cases require this permission. Strongly recommended. |
| Playbooks | Enabled | Playbook status widgets in the Command Center require this permission. Recommended. |

[/only]
