# Reports permissions

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Users and roles management > Roles management > Role permissions by component > Dashboards and Reports permissions > Reports permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/dashboards-and-reports-permissions/reports-permissions
Products: cortex-agentix
Summary: Configure Cortex AgentiX permissions for reports, report templates, object access, and security data visibility.
Controls access to the generation and management of documented security summaries, ranging from shift handoffs to compliance evidence

Cortex AgentiX enforces least-privileged per-object access by allowing you to manage access for custom (user-defined) report templates. For more information, see [Manage access to objects](../../../manage-access-to-objects.md).

- Enabled: **Create Report Templates**: Enables the **New Template** button, allowing the user to create new custom report templates. The user who creates the report template is designated as the **Owner**.
- Enabled: **Edit Public Report Templates**: Allows the user to modify custom report templates set to **Public**, even if they are not the **Owner**.
- Disabled: Users cannot access reports or report templates. — 

**Required and recommended permissions**

Reports rely on populating data from various functional modules. For reports to be complete, consider the following dependencies:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Cases & Issues | View | Required. Reports containing cases/issue statistics require this permission to populate data. |
