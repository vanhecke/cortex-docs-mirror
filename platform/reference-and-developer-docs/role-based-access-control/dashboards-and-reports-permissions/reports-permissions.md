# Reports permissions
> Manage access to Cortex reports and custom report templates.
Applies to: XSIAM XDR AGENTIX
src: cortex-xsiam/reference-and-developer-docs/role-based-access-control/dashboards-and-reports-permissions/reports-permissions, cortex-xdr/reference-and-developer-docs/role-based-access-control/dashboards-and-reports-permissions/reports-permissions, cortex-agentix/configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/dashboards-and-reports-permissions/reports-permissions

Controls access to the generation and management of documented security summaries, ranging from shift handoffs to compliance evidence

[only XSIAM AGENTIX]

Cortex enforces least-privileged per-object access by allowing you to manage access for custom (user-defined) report templates. For more information, see [Manage access to objects](../../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-access-to-objects.md).

[/only]

[only XDR]

Cortex XDR enforces least-privilege per-object access by allowing you to manage access for custom (user-defined) report templates. For more information, see [Manage access to objects](../../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-access-to-objects.md).

[/only]

| Permission | Description | Roles Example |
|---|---|---|
| Enabled | Access permissions change depending on the per-object access and sub-permissions granted as explained below. For example, when Reports are enabled users can view existing reports, but access to the Widget Library is dependent on Editor permissions.
Other access permissions include create, manage, and delete report templates, and generate new reports.
When set to **Enabled**, you can grant the following additional permissions:

- **Create Report Templates**: Enables the **New Template** button, allowing the user to create new custom report templates. The user who creates the report template is designated as the **Owner**.

- **Edit Public Report Templates**: Allows the user to modify custom report templates set to **Public**, even if they are not the **Owner**.

| Most roles should be able to view and edit reports. |
| Disabled | Users cannot access reports or report templates. | |

### Required and recommended permissions

Reports rely on populating data from various functional modules. For reports to be complete, consider the following dependencies:

[only XSIAM XDR]

| Permission | Permission Level | Reason |
|---|---|---|
| Cases & Issues | View | Required. Reports containing cases/issue statistics require this permission to populate data. |
| Agent Administrations | View | Strongly Recommended. Reports containing endpoint metrics require this permission. |
| Asset Inventory | View | Recommended: Reports containing asset information require this permission. |
| Compliance | View | Recommended. Compliance reports require this permission to include compliance metrics. |

[/only]

[only AGENTIX]

| Permission | Permission Level | Reason |
|---|---|---|
| Cases & Issues | View | Required. Reports containing cases/issue statistics require this permission to populate data. |

[/only]
