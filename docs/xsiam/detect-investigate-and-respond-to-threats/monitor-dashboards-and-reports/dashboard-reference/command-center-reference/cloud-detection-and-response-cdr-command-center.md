# Cloud Detection and Response (CDR) Command Center

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Monitor dashboards and reports > Dashboard reference > Command Center reference > Cloud Detection and Response (CDR) Command Center
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/dashboard-reference/command-center-reference/cloud-detection-and-response-cdr-command-center
Products: cortex-xsiam
Summary: Use the Cortex XSIAM CDR Command Center to monitor cloud detection and response operations.
The Cloud Detection and Respond (CDR) Command Center dashboard provides a dynamic overview of your cloud-based security operations. It includes details about your cloud assets and projects, related cases, risks, and vulnerabilities. From the dashboard, you can drill down to dedicated views for further investigation into your platform.

> **Note:** ### Notice
>
> **Note:** Requires Cortex XSIAM Premium, or any other XSIAM license with the Cloud Runtime Security or the Cloud Posture Security add-on.

[image: Cloud_command_center.png]

The following table describes each section on the **Cloud Detection and Respond (CDR) Command Center**:

- Accounts: Displays information about your cloud accounts, the total number of assets configured per account, and the total number of cloud projects from your cloud accounts. Hover over the total number of assets to see a breakdown by category, and click on an account to drill down to the assets for the selected account. Line colors represent the connectivity status of the assets. You can hover over the lines to see a breakdown of data ingestion or details of collection errors.
- Cases: Displays the total number of cases opened in the timeframe that are associated with your cloud assets, broken down by severity. Cases are broken down into automated and manual cases, where automated cases contain at least one playbook. You can also see the top nine open cases as ranked by SmartScore.
- Key performance indicators: Risks identified, including attack paths, configurations, and vulnerabilities.
- Key performance indicators: Total number of assets discovered in the cloud.
- Key performance indicators: Cloud data ingested by your cloud platforms in the timeframe, including flow logs and audit logs.
