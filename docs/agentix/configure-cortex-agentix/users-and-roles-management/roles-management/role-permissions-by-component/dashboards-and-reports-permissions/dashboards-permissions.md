# Dashboards permissions

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Users and roles management > Roles management > Role permissions by component > Dashboards and Reports permissions > Dashboards permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/dashboards-and-reports-permissions/dashboards-permissions
Products: cortex-agentix
Summary: Configure Cortex AgentiX dashboard permissions for viewing, creating, sharing, and accessing widget data.
This is a master permission. To view any specific dashboard (e.g., Command Center), this primary permission must first be set to **Enabled.**

* Functionality: When enabled, users can manage the Dashboard Manager, use the widget library, and view accessible dashboards.
* Scope-Based Access Control (SBAC): Access to a dashboard does not grant access to the underlying data. If a user lacks the necessary SBAC data scope, widgets may appear empty or show errors
* Privacy: New dashboards are private by default. Administrators can configure sharing permissions under **Settings** → **Configurations** → **Access Management** → **Objects**.
* Predefined system dashboards and Marketplace dashboards cannot be deleted or have their privacy changed.

For more information on dashboards, see [Overview of dashboards and reports](../../../../../detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/overview-of-dashboards-and-reports.md).

- Enabled: **Create Dashboards**: Enables users to create custom dashboards. The creator becomes the owner with full control to edit, delete, and manage sharing for that dashboard.
- Enabled: **Edit Public Dashboards**: Enables users to modify custom dashboards that an owner has made public. By default, only the owner can edit a public dashboard.
&gt; **Note:**
> By default, all new dashboards are restricted (private) and visible only to the creator (the owner). An administrator (or role with equivalent access) can configure how dashboards are shared across the tenant under **Settings** → **Configurations** → **Access Management** → **Objects**. These settings control whether dashboard owners are allowed to share their restricted dashboards directly with other users. For more information, see [Manage access to objects](../../../manage-access-to-objects.md).
</li></ul> | Most roles should have Dashboards enabled and for users to create and edit dashboards. |
| Disabled    | Users cannot access the Dashboard Manager or view any dashboards.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |                                                                                        |

**Required and recommended permissions**

Dashboards rely on data from across the platform. For widgets to populate correctly, consider these dependencies:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Cases & Issues | View | Dashboard widgets displaying case/issue data will show empty without this permission. Required. |
| Query Center | View | Query-based dashboard widgets require XQL query execution capability. Required. |
