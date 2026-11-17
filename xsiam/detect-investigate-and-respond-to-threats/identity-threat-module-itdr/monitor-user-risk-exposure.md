---
description: >-
  Monitor user risk exposure in Cortex XSIAM ITDR to identify risky identity
  activity and prioritize response.
tags:
  - cortex-xsiam
---

# Monitor user risk exposure

{% hint style="info" %}
This page describes the Identity Security dashboard with only ITDR enabled. For more information about the unified identity dashboard, which includes both ISPM and ITDR, see [Identity Security dashboard](https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/dashboard-reference/system-dashboards/identity-security).
{% endhint %}

The Identity Security dashboard provides a complete overview of your identity inventory and associated risks. It tracks your team's case resolution rate and prioritizes high-risk users alongside the most severe open threat cases. ITDR detects suspicious behaviors, evaluates conditional access results, and assesses Active Directory posture to highlight the most critical vulnerabilities requiring immediate attention.

To open the dashboard, go to **Modules → Identity Security → Overview**. The dashboard is also listed as **Identity Security** on the Dashboards page.

Most numbers, rows, and segments on the dashboard link to the page behind them, which opens in a new tab. Individual cases and assets open in a side panel. All widgets show only the assets, issues, and cases within your scope.

#### Role-Based Access

To open the Identity Security dashboard, you need **View** permissions for **Dashboards** and **Identity Security Runtime**.

To view data within specific widgets, you need the following additional permissions:

| Widget                                            | Required Permission                | Notes                                                                                                                        |
| ------------------------------------------------- | ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **Identity Security Overview** & **Risk Summary** | View - Identity Security Dashboard | Included by default in the Identity Security Runtime Administrator and Viewer roles. Must be manually added to custom roles. |
| **Top Runtime Cases**                             | View - Identity Security Runtime   |                                                                                                                              |
| **Conditional Access**                            | View - Conditional Access Policy   | Located under Identity Security Runtime.                                                                                     |

**Note:** If you can access the dashboard but lack the specific permission for a widget, it will display a "Permission Required" message.

#### Data Freshness

* **10-Minute Reload:** Every widget except the Identity Security Overview widget is reloaded every 10 minutes by default.
* **Daily Calculation:** The Identity Security Overview widget is calculated once a day. A single **Last updated** timestamp next to **Connected Applications** shows when the last calculation ran. Changes in your environment (for example, a newly connected account) appear only after the next calculation, so the widget's numbers might not match the linked pages, which show live data. Use the widget to spot trends and priorities, and the linked pages to see the current state.
* **Manual Refresh:** To reload a widget immediately, select its refresh button, which appears at the bottom when you mouse over it. To reload all of them at once, select the dashboard's refresh button in the top right corner. The Identity Security Overview widget doesn't have its own refresh button, and the dashboard's refresh button doesn't reload it.

#### What counts as an Identity case

Cases appear on the dashboard if they relate to identity:

* **Posture cases:** Cases that include at least one issue in the Identity category.
* **Runtime cases:** Security cases tagged as **Identity Threat** or **Identity Analytics**.

When you follow a link from the dashboard to the Cases page, Cortex applies the matching filters for you.

#### Dashboard widgets

**Identity Security Overview** runs across the top of the dashboard. While it has no title, you can recognize it by the total number of accounts in its top-left corner. It shows how much of your identity estate Cortex can see, what that estate is made up of, how many identity cases are open, and which identities carry the most risk.

**Environment Filter**: At the top, you can select one or more of **Cloud, SaaS,** and **On-premises**. The selected environments are highlighted, and all sections of this specific widget update to show only data from those environments (other widgets on the dashboard aren't affected). If you select a single environment and follow a link to an inventory page, it opens on the matching tab. If you select multiple, the inventory opens without an environment tab selected.

**Accounts and Connected Applications** shows the scope of what Cortex is monitoring to confirm expected coverage.

* **Definitions:** An account is a connected instance of a provider (Entra ID tenant, Okta org, or Active Directory domain). A provider counts as active once Cortex discovers at least one identity in one of its accounts.
* **Licenses:** Counts every account with identities in Cortex. This includes on-premises Active Directory.
* **Display:** Provider icons show active providers. Hover to see the provider name and account count. Shows up to five providers; if you have more, hover over the indicator to view them.
* **Missing Providers:** If a provider is missing or has fewer accounts than expected, Cortex isn't discovering identities there, so risks won't appear on the dashboard. Fix this by onboarding the integration via **Settings → Data Sources & Integrations → + Add new**.

**Identity Summary** shows the total number of identities in your environment. Use it to watch for identity sprawl: a sudden jump, especially in non-humans or policies, can point to automation creating credentials that aren't being managed. The total is broken down by type:

* **Humans:** People who sign in. Cortex links a person's separate accounts (for example, Okta, Entra ID, AWS IAM) into a single unified human identity.
* **Non-humans:** Accounts/credentials used by applications and automated processes. Includes:
  * **Service accounts:** Machine identities (AWS roles, Azure service principals, bots, OAuth add-ons). Stays the same identity even when credentials rotate.
  * **Secrets:** API keys/tokens. Each secret is its own identity.
* **Agents:** AI agents with their own identity.
* **Groups:** Collections of identities (teams/user groups). Members inherit roles/policies, and groups can be nested.
* **Policies:** Objects a platform uses to grant access (AWS/OCI policies, Azure/GCP roles, SaaS profiles). Policies give access rather than holding it.

**Open Cases** shows how many identity cases are currently open to track resolution speed. Includes a 30-day trend percentage and a line chart (Open vs. Resolved) with one data point per week. Hover over a point for exact dates/numbers.

The widget counts runtime cases (threat detection/analytics) and AD posture cases. Select the total or a specific severity to open the Cases page in a new tab.\
**Note:**\
The widget's environment filter isn't applied to the Cases page, so the page might show more cases.

**High-Risk Identities** lists identities (unified humans, non-humans, or AI agents) with open identity threat cases, helping you prioritize investigations. Groups and policies aren't listed. For AI agents, it counts cases associated with the agent's non-human identity. You can filter the list from the widget menu with the **Environment contains** filter.

* **Ranking:** Ranked first by number of Critical cases, then High, Medium, Low, and finally by the total number of cases. (for example, one critical case ranks above several medium cases).
* **Display Fields:**
  * **Trend:** Position change over 30 days. Moving up or entering the list means accumulating severe cases (potential compromise).
    * Up/Down arrow & number: Moved up or down by that many places.
    * Equals sign (=): Position hasn't changed.
    * Empty cell: New to the list (wasn't there 30 days ago).
  * **Identity:** Name and type icon. Unified human identities have a badge showing the number of linked accounts.
  * **Cases Breakdown:** Open cases by severity.

**Top Runtime Cases** lists the 10 highest-scoring open identity threat cases to serve as your starting point for runtime triage. The score reflects case urgency. Shows the case title, score, creation date, and severity. Select a case for side-panel details, or **View all** for the filtered Cases page.

**Top Posture Issues** displays up to 10 detection rules with the most open identity posture issues. A rule raising issues across multiple environments appears in separate rows per environment. Shows the rule name, environment (Cloud, SaaS, or On-premises), severity, and open issue count. Select a row to view issues with the status **New** or **In Progress**.

**Risk Summary** shows how many identities fall into risk categories, and how many have additional risk factors (inactive or accessing sensitive data). Reflects the current state of your environment. Selecting a bar opens the filtered All Identities inventory.

* **Users at risk**
  1. **Users at risk:** Active Directory users with a risk score today.
  2. **High risk:** Users at the high risk level.
  3. **Triggering CAP:** High-risk users who triggered a Cortex ITDR conditional access policy today.
* **Admins:** Identities with admin permissions in Active Directory (belonging to a privileged group directly or nested).
  1. **Admins:** All admins.
  2. **Inactive admins:** Admins with no activity for >90 days.
  3. **Admins with access to sensitive data:** Inactive admins with access to sensitive data.
* **Overprivileged Identities**
  1. **Overprivileged identities:** All overprivileged identities.\
     Note: The linked inventory might list more identities than the bar counts because the bar excludes identities without a name.
  2. **Overprivileged and inactive:** Overprivileged identities with no activity for >90 days.
  3. **Identities with access to sensitive data:** Overprivileged, inactive identities with access to sensitive data.

#### Conditional Access

The **Conditional Access Attempts** widget shows how your Cortex ITDR conditional access policies handled authentication attempts over the last 30 days. Use it to verify policy effectiveness and spot unusual activity . For example, a sudden spike in Block or MFA attempts can indicate password spraying. The widget shows the total number of attempts, with a trend percentage compared with the previous 30 days.

A multi-series line chart shows attempts over time by outcome:

* **Allow:** The authentication was allowed without additional checks.
* **MFA:** The user had to complete multi-factor authentication.
* **Block:** The authentication was blocked.

Hover over a data point to see the time and the number of attempts.

Results from policies in Monitor mode, which only simulate their effect, aren't included.
