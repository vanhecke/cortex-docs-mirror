---
description: >-
  Monitor Kubernetes security posture, protection coverage, and risks from one
  dashboard.
tags:
  - cortex-cloud
  - kspm
---

# KSPM dashboard

{% hint style="info" %}
### Important

Users can access all information on the dashboard when their user access is scoped to view **All assets** or assigned to the Instance Administrator role. Otherwise, users with granular scoping set to **No assets** or **Select asset groups** will have limited access to the dashboard. For more information on Scope-Based Access Control (SBAC), see [Manage user scope](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-user-scope) in the Cortex Cloud Runtime Security Documentation or [Manage user scope](https://app.gitbook.com/s/Hpcayc1yGiwVhvGJ7DK1/onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-user-scope) in the Cortex Cloud Posture Management Documentation.
{% endhint %}

The KSPM dashboard provides a centralized overview of your entire Kubernetes environment, enabling you to quickly identify risks and prioritize remediation actions. The KSPM dashboard is included in the predefined dashboards. Select a cluster or a count in a widget to open the cluster's **Risks** tab, already filtered to what you selected.

To access the KSPM dashboard, select **Dashboards & Reports** → **Dashboard** or **Modules** → **Kubernetes Security** → **KSPM Dashboard** . From the dashboard header, a drop-down menu lists all available predefined and custom dashboards. Select **KSPM**. You can use the filtering options at the top of the dashboard to focus on specific cloud accounts and clusters.

The dashboard consolidates critical security and operational data into the following widgets, allowing you to assess your security posture at a glance:

* **Kubernetes assets overview**: Obtain a high-level inventory of your Kubernetes environment, displaying the total count of clusters, namespaces, nodes, and workloads. Click on the drop-down icon for each asset to see a detailed breakdown of the Kubernetes platform type or workload. Click on an asset type to go to the **Kubernetes Resources** page, filtered according to that asset type.
* **Cluster protection coverage**: This widget shows the percentage of clusters that are fully protected for real time protection and posture management are installed on this cluster. protected with posture management, protected with real-time management, or unprotected. Identify your protection coverage gaps so that you can prioritize the riskiest clusters and onboarding of unprotected clusters. Click on the **more options** icon to see all clusters in the **Kubernetes Connectivity Management** page. Clicking on each state takes you to the Kubernetes Cluster page filtered by the state.
* **Top clusters by Malware**: A list of cluster names and the total count of malware detected within them to allow for quick identification and response to active threats. Click a cluster row to open that cluster's **Risks** tab, filtered to malware. Click on the **more options** icon to go to the **Policy Management** page.
* **Kubernetes Environment Issues**: Displays the open issues across your Kubernetes environment by severity.
* **Top clusters by vulnerabilities**: Kubernetes clusters are ranked based on the number of high-severity vulnerabilities, ranked by CVSS score. Click a cluster row to open that cluster's **Risks** tab, filtered to vulnerabilities. Click on the **more options** icon to see all clusters in the **Kubernetes Connectivity Management** page or to go to the **Vulnerability Policies Management** page.
* **Top clusters by Secrets**: Shows the number of unsecured secrets found within your clusters. Click a cluster row to open that cluster's **Risks** tab, filtered to secrets. Click on the **more options** icon to go to the **Policy Management** page.
