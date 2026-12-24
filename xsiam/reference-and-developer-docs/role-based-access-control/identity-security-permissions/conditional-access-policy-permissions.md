---
description: >-
  Control access to ITDR Conditional Access Policy rules and logs in Cortex
  XSIAM.
tags:
  - cortex-xsiam
---

# Conditional Access Policy permissions

**Applies to:** ITDR only. Requires the ITDR add-on.

**What it controls in Cortex XSIAM:**

* **Conditional Access Policy rules and logs:** **Modules** → **Identity Security** → **Conditional Access Policies** → **Rules** and **Logs**. For more information, see [Enforce dynamic access control with CAP](../../../detect-investigate-and-respond-to-threats/identity-threat-module-itdr/conditional-access-policy).
* **Conditional Access in identity profiles:** The **Conditional Access** section of an Identity profile, under **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Requires View/Edit. For more information, see [Set up Identity Profiles](../../../../detect-investigate-and-respond-to-threats/identity-threat-module-itdr/get-started-with-itdr#set-up-identity-profiles).
* **Conditional Access Attempts widget** on the Identity Security dashboard.

| Permission | Description                                                                                                                                                              | Roles Example                                                                                                                                                                      |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| None       | No access to Conditional Access Policy rules and logs.                                                                                                                   | SOC Tier-1 Analyst: Access policy configuration isn't part of triage.                                                                                                              |
| View       | Read-only access to the Conditional Access Policy **Rules** and **Logs** pages and the Conditional Access Attempts widget.                                               | <ul><li>SOC Tier-2 and 3 Analysts: Review policy enforcement and authentication logs.</li><li>Threat Hunter: Investigate blocked and challenged authentication attempts.</li></ul> |
| View/Edit  | All View capabilities, plus creating, editing, reordering, enabling, disabling, and deleting rules, and configuring the Conditional Access section of identity profiles. | Security Engineer: Create and tune Conditional Access Policy rules.                                                                                                                |

## Required and recommended permissions

Consider adding the following permissions:

| Permission                | Permission Level | Reason                                                                                                                                                                                      |
| ------------------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Identity Security Runtime | View             | Recommended. Shows the Conditional Access summary and the applicable Conditional Access Policy rules in the User Risk View.                                                                 |
| Dashboards                | Enabled          | Recommended. Needed to open the Identity Security dashboard and see the Conditional Access Attempts widget. The **Create Dashboards** and **Edit Public Dashboards** options aren't needed. |
| Audit                     | View             | Recommended to track changes to Conditional Access Policy rules.                                                                                                                            |
