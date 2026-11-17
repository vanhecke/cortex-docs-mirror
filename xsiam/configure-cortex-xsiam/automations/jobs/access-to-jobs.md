---
description: Control access to Cortex XSIAM jobs using roles and permissions.
tags:
  - cortex-xsiam
---

# Access to Jobs

Access to the **Jobs** page is governed by Role-Based Access Control (RBAC).

* **Role permissions**: An administrator must configure the user's role with the **Jobs** permission. For more information, see [Jobs permissions](../../../reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/automation-permissions/jobs-permissions).
* **Visibility**: Users with at least **View** permissions can see all jobs in the environment.
* **Least privilege**: Administrators can grant these permissions via custom roles without any requirement for full administrative privileges.
* **Viewing results**: Viewing the execution details, such as the Work Plan, requires your role to have permissions for **Cases & Issues**.
