---
description: Control access to the Identity Security dashboard widgets in Cortex XSIAM.
tags:
  - cortex-xsiam
---

# Identity Security Dashboard permissions

The Identity Security dashboard is shared by Cloud Identity Security and ITDR. This permission controls only the Cloud Identity Security widgets on the dashboard. The ITDR widgets use their own permissions.

{% hint style="info" %}
For Cloud Identity Security, you need a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.
{% endhint %}

**What it controls in Cortex XSIAM:** The data in the Identity Security Overview, Risk Summary, and Top Posture Issues widgets on the Identity Security dashboard (**Modules** → **Identity Security** → **Overview**, also listed as **Identity Security** on the Dashboards page). For more information, see [Identity Security dashboard](../../../detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/dashboard-reference/system-dashboards/identity-security) and [Monitor user risk exposure](../../../detect-investigate-and-respond-to-threats/identity-threat-module-itdr/monitor-user-risk-exposure).

Opening the dashboard is separate from this permission. To open the dashboard, users need [Dashboards](../dashboards-and-reports-permissions/dashboards-permissions) set to **Enabled** and **View** for [Identity Security](..#identity-security). Each widget then appears only if the user has the widget's own permission.

{% hint style="info" %}
The ITDR widgets on the dashboard use permissions: Top Runtime Cases uses [Identity Security Runtime](identity-security-runtime-permissions), and Conditional Access Attempts uses [Conditional Access Policy](conditional-access-policy-permissions).
{% endhint %}

This permission has no View/Edit level.

| Permission | Description                                                                                                                                      | Roles Example                                                                                                                     |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------- |
| None       | The Identity Security Overview, Risk Summary, and Top Posture Issues widgets show a **Permission Required** message.                             | Users who don't monitor identity risk.                                                                                            |
| View       | View the Identity Security Overview and Risk Summary widgets. The Top Posture Issues widget also requires **View** for Cloud Security **Rules**. | <ul><li>SOC Tier-1, 2, and 3 Analysts: Monitor identity risk.</li><li>Security Engineer: Track identity posture trends.</li></ul> |

## Required and recommended permissions

Consider adding the following permissions:

| Permission                                     | Permission Level | Reason                                                                                                                                                                      |
| ---------------------------------------------- | ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Dashboards                                     | Enabled          | Required. Needed to open the Identity Security dashboard. The **Create Dashboards** and **Edit Public Dashboards** options aren't needed.                                   |
| Identity Security or Identity Security Runtime | View             | Required for ITDR. Users need **View** for at least one of them to open the Identity Security dashboard. Identity Security Runtime also shows the Top Runtime Cases widget. |
| Cloud Security Rules                           | View             | Required for the Top Posture Issues widget.                                                                                                                                 |
| Conditional Access Policy                      | View             | Recommended for ITDR. Shows the Conditional Access Attempts widget.                                                                                                         |
