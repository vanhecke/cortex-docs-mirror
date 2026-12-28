---
description: Manage access to automation jobs with object-level roles in Cortex AgentiX.
tags:
  - cortex-agentix
---

# Access to Jobs

Access to the **Jobs** page is governed by Role-Based Access Control (RBAC).

* **Role permissions**: An administrator must configure your user role with the **Jobs** permission (found under **Investigation & Response** > **Automation**). For more information, see [Jobs permissions](../../users-and-roles-management/roles-management/role-permissions-by-component/investigation-and-response-permissions/jobs-permissions).
* **Visibility**: Users with at least **View** permissions can see all jobs in the environment.
* **Least privilege**: Administrators can grant these permissions via custom roles without any requirement for full administrative privileges.
* **Viewing results**: Viewing the execution details, such as the Work Plan, requires your role to have permissions for **Cases & Issues**.
