---
tags:
  - cortex-data-security
---

# Data Security dashboards

Learn more about predefined dashboards, which are out-of-the-box dashboards provided by Palo Alto Networks.

Cortex Data Security provides predefined dashboards that display widgets tailored to the dashboard type. The dashboards can help you monitor different aspects of your environment. To access your default dashboard, select **Dashboards & Reports → Dashboard**. From the dashboard header, a drop-down menu lists all available predefined and custom dashboards. The available dashboards depend on your license type.

Since predefined dashboards are system-managed and cannot be edited or deleted, you can create your own copy of a dashboard by selecting **Save as new**. This allows you to edit the widgets and configuration from your own custom version while preserving the original one.

<details>

<summary>Access and visibility</summary>

Since these dashboards are provided directly by Palo Alto Networks, they follow a standard access model:

* **Always Public**: These dashboards are always Public and visible to all authorized users. Unlike custom dashboards, you do not need to manage a list of who can see them.
* **Role permissions**: Your visibility and access to these dashboards are set by your administrator through your user role. If you are unable to view specific dashboards or perform certain actions, contact your administrator to ensure your role permissions are configured correctly.
* **Data scoping**: While the dashboard structure is public, the data you see within the widgets is automatically filtered based on your authorized data scope. For example, you will only see information for the asset groups you are permitted to view.

</details>

<details>

<summary>Predefined dashboards for Cortex Data Security</summary>

| Dashboard name                      | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cortex Data Security Command Center | A central hub that provides a prioritized high-level summary of cloud accounts, provider scanning health, and asset distribution across all cloud providers, tracking progress over time with 90-day trends for Threat and Posture cases. For more information, see [Cortex Data Security Command Center](data-security-dashboards/cortex-data-security-command-center).                                                                                                                                                                                                                                                                                  |
| Data Security                       | <p>Discover and visualize all your data assets across the different cloud services, which will help you understand where the sensitive data is, how it is used and how it is moving across the organization.<br>For more information, see <a href="data-security-dashboards/data-security-dashboard">Data Security dashboard</a>.</p>                                                                                                                                                                                                                                                                                                                     |
| AI Security                         | <p>The Cortex Data Security AI Security overview dashboard serves as the central hub for information on the AI ecosystem within the organization. It provides a comprehensive overview of AI security posture and is designed to help users quickly access relevant information. The layout and organization of the dashboard are tailored to guide you in understanding the AI environment and determining the next steps to take for effective AI governance.<br>For more information, see <a href="https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/cortex-cloud-ai-security/what-is-cortex-cloud-ai-security">What is Cortex Cloud AI Security</a>.</p> |
| Identity Security                   | <p>You can use the Identity Security dashboard to ensure that your identity estate is fully covered from a security perspective. The Identity Security dashboard helps you perform actions such as monitoring your identity inventory, detecting the top critical issues and findings in your environment, identifying risky identities, discovering admins and admins at risk, and analyzing 3rd-party access.<br>For more information, see <a href="https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/cortex-cloud-identity-security/what-is-cortex-cloud-identity-security">What is Cortex Cloud Identity Security</a>.</p>                               |

</details>
