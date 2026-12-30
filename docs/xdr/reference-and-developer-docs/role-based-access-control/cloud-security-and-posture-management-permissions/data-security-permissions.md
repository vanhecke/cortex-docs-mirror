# Data Security permissions

Path: Cortex XDR Documentation > Reference and developer docs > Role-Based Access Control > Cloud Security and Posture Management permissions > Data Security permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/cloud-security-and-posture-management-permissions/data-security-permissions
Products: cortex-xdr
Summary: Configure permissions for Data Security.
The Data Security permission includes the following permissions:

* Endpoint DLP: Includes permissions such as Data-in-motion rules and Endpoint Applications. For more information about Endpoint DLP permissions, see [Data Security - Endpoint DLP permissions](../data-security-endpoint-dlp-permissions.md).
* Data Security: Data Security Posture Management (DSPM)

This section controls access to the DSPM features, which provide deep visibility into cloud data assets (such as storage buckets, databases, and backups) and their underlying data objects (files, columns, and tables). It also controls access to the Data Pattern Inventory, Data Security Detection Rules, and the Data Security Issues queue.

Users access DSPM from Modules → Data Security.

Requires Cloud Posture Security or Cloud Runtime Security license.

- None: Users cannot access the DSPM pages (All Assets, Disks, Storage Buckets, Databases, Backups), data objects (Files, Columns, Tables), Data Pattern Inventory, Data Security Issues (posture and threats), and Detection Rules. — SOC Tier-1 Analyst: Data security posture management is outside the triage scope.
- View: SOC Tier-2 and 3 Analysts: May need to review data asset context when investigating data-related cases.
- View: Threat Hunter: May need to understand the data asset landscape for comprehensive threat hunting.
- View/Edit: Full control over DSPM features. Users can trigger manual data scans, manage data asset configurations, interact with data security issues (acknowledge and remediate), and manage the overview dashboard. All action buttons and management forms are accessible. — Security Engineer: Responsible for configuring data security scanning and managing data classifications.

Required and recommended permissions

To effectively secure cloud data and investigate complex data-centric threats, administrators and analysts require deep visibility into the underlying cloud configurations and standard investigation tools. Consider adding the following permissions:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Cases & Issues | View | Strongly recommended to view Cloud Data Security issues. |
| Data Sources | View | Recommended. Allows checking the data source status. View/Edit: Recommended. Configure cloud data source integrations. |
| Asset Inventory | View | Recommended to view the asset context related to data security findings. |
