# System dashboards
> Reference built-in dashboards for monitoring Cortex data.
Applies to: CLOUD-PM CLOUD-RT
Other versions: XSIAM XDR AGENTIX `../../../detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/dashboard-reference/system-dashboards.md`
src: cortex-cloud-posture-management/dashboards-and-reports/monitor-dashboards-and-reports/dashboard-reference/system-dashboards, cortex-cloud-runtime-security/dashboards-and-reports/monitor-dashboards-and-reports/dashboard-reference/system-dashboards

System dashboards help you monitor and evaluate various aspects of your environment. You can access your default view by navigating to **Dashboards & Reports → Dashboard**. To change the displayed dashboard, click the dashboard name and select from the dashboard menu.

Because system dashboards are managed by the platform and cannot be edited or deleted, you can duplicate any dashboard in the **Dashboard Manager**. This creates a customizable version you can modify freely while keeping the original template intact.

[only CLOUD-PM]

| Dashboard | Improved Description |
|---|---|
| **AI Security** | **Assess** your organization’s AI ecosystem and security posture to guide governance decisions and prioritize risk-mitigation steps.

### Note
For more details, see [What is Cortex Cloud AI Security?](../../../cortex-cloud-ai-security/what-is-cortex-cloud-ai-security.md).
|
| **API Security Management** | **Identify** and mitigate threats and vulnerabilities across cloud services by monitoring risky API funnels, regional attack patterns, attack traffic trends, and sensitive data exposure. |
| **Application Security** | **Evaluate** your application security posture through targeted insights into exposed assets, code vulnerabilities, and CI/CD pipeline issues. |
| **Automation Insights** | **Review** high-level automation performance, tracking automatically closed issues and execution trends over time. |
| **Compliance Overview** | **Review** your organization’s compliance performance against industry standards and internal security frameworks.

[/only]

[only CLOUD-RT]

| Dashboard | Improved Description |
|---|---|
| **Agent Management** | **Track** the status, content versions, and OS distribution of all deployed agents across your organization. |
| **AI Security** | **Assess** your organization’s AI ecosystem and security posture to guide governance decisions and prioritize risk-mitigation steps.

### Note
For more details, see [What is Cortex Cloud AI Security?](../../../cortex-cloud-ai-security/what-is-cortex-cloud-ai-security.md).
|
| **API Security Management** | **Identify** and mitigate threats and vulnerabilities across cloud services by monitoring risky API funnels, regional attack patterns, attack traffic trends, and sensitive data exposure. |
| **Application Security** | **Evaluate** your application security posture through targeted insights into exposed assets, code vulnerabilities, and CI/CD pipeline issues. |
| **Automation Insights** | **Review** high-level automation performance, tracking automatically closed issues and execution trends over time. |
| **Case Management** | **Analyze** top cases, host activity, and assignee workloads across your environment.

### Tip
Select the star in the right corner of a widget to filter the data for cases that match case-starring policies. A purple star indicates that the widget is displaying only starred cases.
|
| **Compliance Overview** | **Review** your organization’s compliance performance against industry standards and internal security frameworks.

[/only]

### Note
For more details, see [Compliance Overview Dashboard](../../../cloud-security/monitor-and-track-compliance-adherence/compliance-overview-dashboard.md).
|
| **Cortex Consumption** | **Track** your cloud consumption with a detailed breakdown by workload type, date range, and other usage details across all your cloud accounts.

### Note
For more details, see [Cortex Consumption](../../../detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/dashboard-reference/system-dashboards/cortex-cloud-consumption.md).
|
| **Cloud Security Operations** | **Assess** and resolve high-impact cloud security issues quickly to maintain a strong security operational posture.

### Note
For more details, see [Cloud Security Operations](../../../detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/dashboard-reference/system-dashboards/cloud-security-operations.md).
|
| **Data Security** | **Discover** and visualize all your data assets across the different cloud services, which will help you understand where the sensitive data is, how it is used and how it is moving across the organization.

### Note
For more details, see [What is Cortex Data Security?](../../../data-security/cortex-data-security.md).
|
| **Identity Security** | **Monitor** your identity inventory and coverage, track open identity cases, and prioritize the high-risk identities, runtime cases, and posture issues to address first. Review your admins, overprivileged identities, users at risk, conditional access results, and compliance scores.

### Note
The widgets you see depend on whether you have Identity Security Posture Management (ISPM), Identity Threat Detection and Response (ITDR), or both. For more details, see [Identity Security](../../../detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/dashboard-reference/system-dashboards/identity-security.md).
|
| **KSPM (Kubernetes Security Posture Management)** | **Investigate** Kubernetes clusters, assets, and resources to locate unprotected areas, vulnerabilities, malware, and exposed secrets.

### Note
Full access requires 'All assets' scoping or Instance Administrator privileges. Restricted access applies under granular SBAC scoping. For details, see Onboard the Kubernetes Connector and [Manage user scope](../../../onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-user-scope.md).
|
| **My Dashboard** | **Manage** personal case assignments and monitor individual Mean Time to Respond (MTTR) performance. |
| **Troubleshooting Instances** | **Diagnose** integration failures by analyzing command and execution errors at the individual instance level. |
| **Troubleshooting Playbooks** | **Debug** playbook and task execution errors using focused runtime metrics and failure analysis. |
