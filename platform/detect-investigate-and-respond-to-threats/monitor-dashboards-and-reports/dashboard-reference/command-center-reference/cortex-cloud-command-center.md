# Cortex Command Center
> Use Cortex Command Center in Cortex to monitor cloud security operations and insights.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/dashboard-reference/command-center-reference/cortex-cloud-command-center, cortex-xdr/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/dashboard-reference/command-center-reference/cortex-cloud-command-center, cortex-cloud-posture-management/dashboards-and-reports/monitor-dashboards-and-reports/dashboard-reference/command-center-reference/cortex-cloud-command-center, cortex-cloud-runtime-security/dashboards-and-reports/monitor-dashboards-and-reports/dashboard-reference/command-center-reference/cortex-cloud-command-center, cortex-agentix/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/dashboard-reference/command-center-reference/cortex-cloud-command-center

Cortex Command Center serves as your centralized landing experience designed to provide immediate visibility into your security posture and current environmental status. It presents a high-level summary of your account health, asset distribution, and assets at risk to help you get a snapshot of your compliance and vulnerability posture. Through a unified view of your security domains, you can monitor active threats, immediate threats, and initiatives sorted by severity and impact. This interface provides direct pathways to your inventory searches, operational dashboards, graphs, and compliance reports while highlighting top-priority issues.

The following image shows the Cortex Command Center dashboard:

Cortex Command Center dashboard

### **Interactive navigation and drilldown**

All metrics, status indicators, and list items in Cortex Command Center are interactive. Selecting a high-level summary element opens a filtered view of the underlying data, allowing you to move from environmental overviews to your asset inventories, threat cases, or remediation workflows.

Select one or more provider cards to filter the top section of the dashboard, from **Total Assets at Risk** through the **Active Threats**, **Immediate Threats**, and **Initiatives** cards. The sections below the cards always show results from all providers.

### **Environmental health and inventory**

This section displays your cloud footprint and its operational status.

* **Provider health summary**: You can monitor your account counts and percentage health across connected providers to verify scanning status.
* **Asset class distribution**: This view categorizes your infrastructure into classes such as AI, Compute, Identity, API, Data, Network, and Other, displaying the total count and the number of your assets currently at risk.

### **Risk and threat analysis**

These widgets centralize your active security investigations and prioritize your response efforts.

The Cortex case engine consolidates open issues into open cases, which are further analyzed and displayed as follows:

[only XSIAM XDR CLOUD-PM CLOUD-RT]

* **Active Threats**: This component displays your total open threat cases by severity, with the number of cases that have **Actions Available** and **Automation Available**.
* **Immediate Threats**: You can review your open cases that contain an attack path, categorized by severity.
* **Initiatives**: You can track the average progress across your initiatives. Select the card to open your initiatives on the **Cases** page. For more information, see [Case initiatives](../../../investigation-and-response/overview-of-cases/case-initiatives.md).
* **Top Active Threats to Address** and **Top Immediate Threat Cases to Address**: You can review the highest-priority cases of each type and open them directly.

[/only]

[only AGENTIX]

* **Active Threats**: This component displays your total open threat cases by severity, with the number of cases that have **Actions Available** and **Automation Available**.
* **Immediate Threats**: You can review your open cases that contain an attack path, categorized by severity.
* **Initiatives**: You can track the average progress across your initiatives. Select the card to open your initiatives on the **Cases** page.
* **Top Active Threats to Address** and **Top Immediate Threat Cases to Address**: You can review the highest-priority cases of each type and open them directly.

[/only]

**Open Cases** counts only the **Active Threats** and **Immediate Threats** cases. **Open Issues** counts all open issues, so it can be greater than zero while **Open Cases** is zero.

### **Prioritized risk and compliance summaries**

The lower sections of Cortex Command Center aggregate your high-impact risks and regulatory status to assist in cross-functional prioritization.

* **Vulnerability Summary**: This section displays a quantitative count of unique risky vulnerability issues, categorized by critical and high severity, weaponized exploits, and available fixes.
* **Top Risky Vulnerabilities**: You can access a prioritized list of specific vulnerabilities sorted by CVSS and EPSS scores, which includes the publish date and the number of your impacted assets for each entry.
* **Compliance Summary**: This view provides the number of your compliance standards and a breakdown of your compliance standards by score.
* **Standards Status**: You can monitor the specific assessment percentage for individual standards, such as ISO-27001, and see the total number of controls assessed within each framework.

In addition, navigation links are provided, enabling you to select **Manage Vulnerabilities** or **View Compliance Center** to transition from these summaries to your specialized management environments.
