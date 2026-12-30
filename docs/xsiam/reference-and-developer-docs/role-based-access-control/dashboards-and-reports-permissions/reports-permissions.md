# Reports permissions

Path: Cortex XSIAM Documentation > Reference and developer docs > Role-Based Access Control > Dashboards and Reports permissions > Reports permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/role-based-access-control/dashboards-and-reports-permissions/reports-permissions
Products: cortex-xsiam
Summary: Manage access to Cortex XSIAM reports and custom report templates.
Controls access to the generation and management of documented security summaries, ranging from shift handoffs to compliance evidence

Cortex XSIAM enforces least-privileged per-object access by allowing you to manage access for custom (user-defined) report templates. For more information, see [Manage access to objects](../../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-access-to-objects.md).

- Enabled: **Create Report Templates**: Enables the **New Template** button, allowing the user to create new custom report templates. The user who creates the report template is designated as the **Owner**.
- Enabled: **Edit Public Report Templates**: Allows the user to modify custom report templates set to **Public**, even if they are not the **Owner**.
- Disabled: Users cannot access reports or report templates. — 

### Required and recommended permissions

Reports rely on populating data from various functional modules. For reports to be complete, consider the following dependencies:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Cases & Issues | View | Required. Reports containing cases/issue statistics require this permission to populate data. |
| Agent Administrations | View | Strongly Recommended. Reports containing endpoint metrics require this permission. |
| Asset Inventory | View | Recommended: Reports containing asset information require this permission. |
| Compliance | View | Recommended. Compliance reports require this permission to include compliance metrics. |
