# Access to Jobs
> Control access to Cortex jobs using roles and permissions.
Applies to: XSIAM AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/automations/jobs/access-to-jobs, cortex-agentix/configure-cortex-agentix/automations/jobs/access-to-jobs

Access to the **Jobs** page is governed by Role-Based Access Control (RBAC).

[only XSIAM]

* **Role permissions**: An administrator must configure the user's role with the **Jobs** permission. For more information, see [Jobs permissions](../../../reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/automation-permissions/jobs-permissions.md).
* **Visibility**: Users with at least **View** permissions can see all jobs in the environment.
* **Least privilege**: Administrators can grant these permissions via custom roles without any requirement for full administrative privileges.
* **Viewing results**: Viewing the execution details, such as the Work Plan, requires your role to have permissions for **Cases & Issues**.

[/only]

[only AGENTIX]

* **Role permissions**: An administrator must configure your user role with the **Jobs** permission (found under **Investigation & Response** > **Automation**). For more information, see [Jobs permissions](../../../reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/automation-permissions/jobs-permissions.md).
* **Visibility**: Users with at least **View** permissions can see all jobs in the environment.
* **Least privilege**: Administrators can grant these permissions via custom roles without any requirement for full administrative privileges.
* **Viewing results**: Viewing the execution details, such as the Work Plan, requires your role to have permissions for **Cases & Issues**.

[/only]
