---
description: Configure permissions for Cloud Security.
tags:
  - cortex-xdr
---

# Cloud Security permissions

You can edit Cloud Security policies and rules permissions by selecting CLOUDSEC when creating or editing a role.

Users manage Cloud Security Policies and Rules by going to Posture Management → Rules & Policies and then selecting Cloud Security either under Policies or Rules.

Requires Cloud Posture Security or Cloud Runtime Security license.

**Rules**

Control Cloud Security Rules, which are individual security detection rules that Cloud Security Policies reference. They define specific configuration checks and compliance requirements, such as checking specific cloud resource settings, mapping specific compliance requirements, and pre-defined security best practice rules.

For more information, see [Cloud Security Rules](https://app.gitbook.com/s/Hpcayc1yGiwVhvGJ7DK1/rules-and-policies/cloud-security-rules-and-policies).

| Permission | Description                                                                                                           | Roles Example                                                                                                                                                                                                   |
| ---------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| None       | No access to Cloud Security Rules.                                                                                    | SOC Tier-1 Analyst: Focus on issue triage, not policy management.                                                                                                                                               |
| View       | Read-only access to Cloud Security Rules, but can't take any action.                                                  | <ul><li>SOC Tier 2 and 3 Analysts: Reference policy configurations during investigations/deep analysis of policy effectiveness.</li><li>Threat Hunter: Understand policy coverage for threat hunting.</li></ul> |
| View/Edit  | Full edit access, including creating, editing, and deleting, copying, and enabling or disabling Cloud Security Rules. | Security Engineer: Create and maintain cloud security rules.                                                                                                                                                    |

**Policies**

Cloud Security Policies allow administrators to define and manage configuration and compliance policies for cloud infrastructure, such as checking cloud resource configurations, mapping compliance frameworks, and identifying security misconfigurations.

For more information, see [Cloud Security Policies](https://app.gitbook.com/s/Hpcayc1yGiwVhvGJ7DK1/rules-and-policies/cloud-security-rules-and-policies).

| Permission | Description                                                                          | Roles Example                                                                                                                                                                                                   |
| ---------- | ------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| None       | No access to Cloud Security Policies.                                                | SOC Tier-1 Analyst: Focus on issue triage, not policy management.                                                                                                                                               |
| View       | Users can access Cloud Security Policies, but can't take any action.                 | <ul><li>SOC Tier 2 and 3 Analysts: Reference policy configurations during investigations/deep analysis of policy effectiveness.</li><li>Threat Hunter: Understand policy coverage for threat hunting.</li></ul> |
| View/Edit  | Full edit access, including creating, editing, and deleting Cloud Security Policies. | Security Engineer: Create and maintain cloud security rules.                                                                                                                                                    |

Required and recommended permissions

Consider adding the following permissions:

| Permissions                   | Permission Level  | Reason                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ----------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cloud Security Command Center | View or View/Edit | <ul><li>View: Strongly recommended. Provides access to the CloudSec Command Center dashboard, which gives a high-level overview of cloud security posture, including asset class views, ingestion data, and value metrics.</li><li>View/Edit: Recommended. Allows editing CloudSec dashboards. Recommended for Security Engineers and Security Admins who need to customize posture dashboards.</li></ul>                                                                                                                 |
| Cloud Security Operations     | View or View/Edit | <ul><li>View: Strongly recommended. Provides access to the CloudSec SecOps dashboard, which shows operational metrics like open action plans, burndown charts, MTTR, top impacted assets/accounts, and action plan breakdowns by category and age. Essential for understanding the operational state of cloud security posture.</li><li>View/Edit: Recommended. Allows editing CloudSec SecOps dashboards. Recommended for Security Engineers and Security Admins who need to customize operational dashboards.</li></ul> |
| Asset Inventory               | View              | Strongly recommended. Provides access to the Unified Asset Inventory, which is the foundation for viewing cloud assets that rules and policies evaluate. Without this, users cannot see the cloud assets that are in scope for policies.                                                                                                                                                                                                                                                                                  |
| Compliance                    | View or View/Edit | <ul><li>View: Recommended. Provides access to Cloud Workload Protection policies. Recommended for users who need a holistic view of both CSPM and CWP posture configurations.</li><li>View/Edit: Recommended. Allows editing Cloud Workload Protection policies. Recommended for Security Engineers and Admins managing both CSPM and CWP.</li></ul>                                                                                                                                                                      |
| Compliance                    | View              | <ul><li>Catalog &#x26; Assessment Profiles: View. Recommended for access to the Compliance module (standards, controls, assessment profiles), as CloudSec rules map to compliance standards, and users benefit from seeing the compliance context.</li><li>Reports: View. Recommended to access for compliance assessment results and reports. Recommended for understanding how rule findings impact compliance posture.</li></ul>                                                                                       |
| Query Center                  | View              | Recommended. Provides access to XQL query capabilities. Recommended for SOC analysts and threat hunters who need to query cloud security data for investigation.                                                                                                                                                                                                                                                                                                                                                          |
