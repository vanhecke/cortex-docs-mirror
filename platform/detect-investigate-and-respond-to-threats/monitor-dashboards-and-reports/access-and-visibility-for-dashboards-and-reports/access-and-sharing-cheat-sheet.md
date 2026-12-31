# Access and sharing cheat sheet
> Use this Cortex reference to manage dashboard and report access and sharing.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/access-and-visibility-for-dashboards-and-reports/access-and-sharing-cheat-sheet, cortex-xdr/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/access-and-visibility-for-dashboards-and-reports/access-and-sharing-cheat-sheet, cortex-cloud-posture-management/dashboards-and-reports/monitor-dashboards-and-reports/access-and-visibility-for-dashboards-and-reports/access-and-sharing-cheat-sheet, cortex-cloud-runtime-security/dashboards-and-reports/monitor-dashboards-and-reports/access-and-visibility-for-dashboards-and-reports/access-and-sharing-cheat-sheet, data-security-documentation/inventory-and-monitoring/dashboards-and-reports/access-and-visibility-for-dashboards-and-reports/access-and-sharing-cheat-sheet, cortex-agentix/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/access-and-visibility-for-dashboards-and-reports/access-and-sharing-cheat-sheet

For detailed information on managing access to Dashboards and reports see [Manage access to objects](../../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-access-to-objects.md).

[only XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX]

| Object | RBAC permissions | Visibility settings | Sharing and duplicating |
|---|---|---|---|
| **Command centers** | • **Dashboards &#x26; Reports > Dashboards > Enabled** and • **Command Center Dashboards > View** | **Public** and visible to all authorized users. | Cannot be duplicated, edited, or deleted. |
| **System dashboards** | **Dashboards &#x26; Reports > Dashboards > Enabled** | **Public** and visible to all authorized users. | • Cannot be edited or deleted. • Users with access to a dashboard can duplicate it or create report templates from it. |
| **Custom dashboards** | **Dashboards &#x26; Reports > Dashboards > Enabled** | **Restricted** by default (can be changed to **Public** in tenant level settings). | • **Owner** can grant **Editor** or **Viewer** permissions to specific users, groups, or API keys, or change the access level to **Public**. • If **Restricted**, users with **Editor** permission can take actions on the dashboard. • Users with **Viewer** permission can view, duplicate, or generate reports. |
| **System report templates** | **Dashboards &#x26; Reports> Reports > Enabled** | **Public** and visible to all authorized users. | • Cannot be edited or deleted. • Users with access to a template can generate reports or duplicate it. |
| **Custom report templates** | **Dashboards &#x26; Reports> Reports > Enabled** | **Restricted** by default (can be changed to **Public** in tenant level settings). | • **Owner** can grant **Editor** or **Viewer** permissions to specific users, groups, or API keys, or change the access level to **Public**. • If **Restricted**, users with **Editor** permission can take actions on the report. • Users with **Viewer** permission can view, duplicate, or generate reports. |
| **Custom widgets** | **Dashboards &#x26; Reports> Reports > Enabled** | **Restricted** by default | • Owner can change the access level to **Public**. • If a widget (Public or Restricted) is included on a shared dashboard, users with access to dashboard can view the widget. |

[/only]

[only XSIAM]

c

[/only]

[only DSPM]

| Object | RBAC permissions | Visibility settings | Sharing and duplicating |
|---|---|---|---|
| **System dashboards** | **Dashboards &#x26; Reports > Dashboards > Enabled** | **Public** and visible to all authorized users. | • Cannot be edited or deleted. • Users with access to a dashboard can duplicate it or create report templates from it. |
| **Custom dashboards** | **Dashboards &#x26; Reports > Dashboards > Enabled** | **Restricted** by default (can be changed to **Public** in tenant level settings). | • **Owner** can grant **Editor** or **Viewer** permissions to specific users, groups, or API keys, or change the access level to **Public**. • If **Restricted**, users with **Editor** permission can take actions on the dashboard. • Users with **Viewer** permission can view, duplicate, or generate reports. |
| **System report templates** | **Dashboards &#x26; Reports> Reports > Enabled** | **Public** and visible to all authorized users. | • Cannot be edited or deleted. • Users with access to a template can generate reports or duplicate it. |
| **Custom report templates** | **Dashboards &#x26; Reports> Reports > Enabled** | **Restricted** by default (can be changed to **Public** in tenant level settings). | • **Owner** can grant **Editor** or **Viewer** permissions to specific users, groups, or API keys, or change the access level to **Public**. • If **Restricted**, users with **Editor** permission can take actions on the report. • Users with **Viewer** permission can view, duplicate, or generate reports. |
| **Custom widgets** | **Dashboards &#x26; Reports> Reports > Enabled** | **Restricted** by default | • Owner can change the access level to **Public**. • If a widget (Public or Restricted) is included on a shared dashboard, users with access to dashboard can view the widget. |

[/only]
