---
description: Control access, visibility, and sharing for dashboards, reports, and widgets.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Access and visibility for dashboards and reports

Access to all dashboard and report data is strictly controlled through per-object access, Role-Based Access Control (RBAC), and Scope-Based Access Control (SBAC). These permissions determine the objects and data a user can see, and dictate how data behaves when elements are copied or shared across different users:

* **RBAC:** Controls whether you have access to dashboards and reports at all and the ability to create new ones. For more information, see [Manage access to custom dashboards](../../onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-access-to-objects/manage-access-to-custom-dashboards) and [Manage access to report templates](../../onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-access-to-objects/manage-access-to-report-templates).
* **Per-object access**: Controls access to specific dashboards and reports. For more information, see [Manage access to objects](../../onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-access-to-objects).
* **SBAC:** Controls the display of data according to your authorized data scope.\
  Dashboard and report data is automatically filtered based on your authorized data scope. For example, you will only see information for the asset groups you are permitted to view.\
  If you have access to a shared dashboard or report but lack the required data scope for the underlying datasets, the dashboard will load, but the widgets may appear empty or display an error. For more information on defining SBAC, see [Manage user scope](../../onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-user-scope).
