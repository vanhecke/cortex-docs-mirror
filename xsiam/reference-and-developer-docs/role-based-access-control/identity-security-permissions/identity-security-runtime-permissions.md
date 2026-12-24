---
description: Control access to ITDR identity threat pages in Cortex XSIAM.
tags:
  - cortex-xsiam
---

# Identity Security Runtime permissions

**Applies to:** ITDR. Requires the ITDR add-on.

**What it controls in Cortex XSIAM:**

* **Identity threat issues:** **Modules** → **Identity Security** → **Issues** → **Threats**.
* **ITDR detection rules:** **Modules** → **Identity Security** → **Detection Rules** → **Threats**.
* **User Risk View:** Right-click a user and select **Open User Risk View**. The User Risk View shows the user's risk score trend, activity timeline, related cases, and MITRE ATT\&CK data. Without the ITDR add-on, the same menu item opens the Identity Analytics **User Card**, which also requires this permission. For more information, see [Investigate user risk](../../../detect-investigate-and-respond-to-threats/identity-threat-module-itdr/investigate-user-risk).
* **User Scores:** **Risk Scores** → **User Scores**.
* **ITDR identities in the identity inventory:** The Active Directory and identity provider identities in **Modules** → **Identity Security** → **Identity Asset Inventory**. Users with this permission can open **Identity Asset Inventory**, **Issues** → **Posture**, **Detection Rules** → **Posture**, and **Overview** without the [Identity Security](..#identity-security) permission.
* **Top Runtime Cases widget** on the Identity Security dashboard. For more information, see [Monitor user risk exposure](../../../detect-investigate-and-respond-to-threats/identity-threat-module-itdr/monitor-user-risk-exposure).

| Permission | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Roles Example                                                                                                                                                |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| None       | <p>Users can't access these pages, and they're hidden from the navigation:</p><ul><li><strong>Modules</strong> → <strong>Identity Security</strong> → <strong>Issues</strong> → <strong>Threats</strong></li><li><strong>Modules</strong> → <strong>Identity Security</strong> → <strong>Detection Rules</strong> → <strong>Threats</strong></li><li><strong>Risk Scores</strong> → <strong>User Scores</strong></li></ul><p>Right-clicking a user doesn't open the User Risk View or the User Card, and the Top Runtime Cases widget isn't shown.</p> | Users who don't investigate identity threats.                                                                                                                |
| View       | Access to the identity threat issues, ITDR detection rules, User Risk View, User Card, User Scores page, and Top Runtime Cases widget.                                                                                                                                                                                                                                                                                                                                                                                                                 | <ul><li>SOC Tier-1, 2, and 3 Analysts: Triage and investigate identity threats.</li><li>Threat Hunter: Investigate risky users and their activity.</li></ul> |
| View/Edit  | Read and write permission for the view permission. Changes to ITDR features are controlled by their own permissions: [Conditional Access Policy](conditional-access-policy-permissions) for Conditional Access Policy rules, **Rules** (Threat Management) for ITDR detection rules, and **Asset Roles Configuration** for asset roles.                                                                                                                                                                                                                | Security Engineer: Full ITDR access, combined with the permissions listed in [Required and recommended permissions](#required-and-recommended-permissions).  |

## Required and recommended permissions

Consider adding the following permissions:

| Permission                     | Permission Level  | Reason                                                                                                                                                                            |
| ------------------------------ | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cases & Issues                 | View              | Required. Needed for **Issues** → **Threats**, the User Risk View, the User Card, and **Risk Scores** → **User Scores**.                                                          |
| Rules (Threat Management)      | View or View/Edit | <ul><li>View: Required to open <strong>Detection Rules</strong> → <strong>Threats</strong>.</li><li>View/Edit: Needed to manage ITDR detection rules.</li></ul>                   |
| Conditional Access Policy      | View              | Recommended. Shows the Conditional Access summary and the applicable Conditional Access Policy rules in the User Risk View.                                                       |
| Asset Roles Configuration      | View or View/Edit | Recommended. Needed to view or manage user asset roles under **Modules** → **Identity Security** → **Role Configuration**.                                                        |
| Asset Inventory & Asset Groups | View              | Required to open **Risk Scores** → **User Scores**.                                                                                                                               |
| Dashboards                     | Enabled           | Recommended. Needed to open the Identity Security dashboard and see the Top Runtime Cases widget. The **Create Dashboards** and **Edit Public Dashboards** options aren't needed. |
| Action Center                  | View/Edit         | Recommended. Needed to track and run response actions against compromised identities.                                                                                             |
| Query Center & Query Library   | View or View/Edit | Recommended. Needed to run and save XQL investigations on identity activity.                                                                                                      |
