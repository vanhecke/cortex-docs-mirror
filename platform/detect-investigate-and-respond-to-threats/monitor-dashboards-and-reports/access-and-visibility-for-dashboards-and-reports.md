# Access and visibility for dashboards and reports
> Control Cortex dashboard and report access, visibility, ownership, and sharing.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/access-and-visibility-for-dashboards-and-reports, cortex-xdr/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/access-and-visibility-for-dashboards-and-reports, cortex-cloud-posture-management/dashboards-and-reports/monitor-dashboards-and-reports/access-and-visibility-for-dashboards-and-reports, cortex-cloud-runtime-security/dashboards-and-reports/monitor-dashboards-and-reports/access-and-visibility-for-dashboards-and-reports, data-security-documentation/inventory-and-monitoring/dashboards-and-reports/access-and-visibility-for-dashboards-and-reports, cortex-agentix/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/access-and-visibility-for-dashboards-and-reports

[only XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX]

Access to all dashboard and report data is strictly controlled through per-object access, Role-Based Access Control (RBAC), and Scope-Based Access Control (SBAC). These permissions determine the objects and data a user can see, and dictate how data behaves when elements are copied or shared across different users:

[/only]

[only DSPM]

Access to all dashboard and report data is strictly controlled through Role-Based Access Control (RBAC) and Scope-Based Access Control (SBAC). These permissions determine the objects and data a user can see, and dictate how data behaves when elements are copied or shared across different users:

[/only]

* **RBAC:** Controls whether you have access to dashboards and reports at all and the ability to create new ones. For more information, see [Manage access to custom dashboards](../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-access-to-objects/manage-access-to-custom-dashboards.md) and [Manage access to report templates](../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-access-to-objects/manage-access-to-report-templates.md).
* **Per-object access**: Controls access to specific dashboards and reports. For more information, see [Manage access to objects](../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-access-to-objects.md).
* **SBAC:** Controls the display of data according to your authorized data scope.\
  Dashboard and report data is automatically filtered based on your authorized data scope. For example, you will only see information for the asset groups you are permitted to view.\
  If you have access to a shared dashboard or report but lack the required data scope for the underlying datasets, the dashboard will load, but the widgets may appear empty or display an error. For more information on defining SBAC, see [Manage user scope](../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-user-scope.md).
