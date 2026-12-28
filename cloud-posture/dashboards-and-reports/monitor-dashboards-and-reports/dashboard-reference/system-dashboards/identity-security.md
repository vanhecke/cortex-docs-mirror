---
description: >-
  Use the Identity Security Dashboard in Cortex Posture Security to get an
  overview of the identities in your environments and the risks associated with
  them
---

# Identity Security

The **Identity Security** dashboard gives you an overview of the identities in your environments and the risks associated with them. What you see depends on the Identity Security features you're licensed for: Identity Security Posture Management (ISPM), Identity Threat Detection and Response (ITDR), or both. Whichever you have, the dashboard summarizes your identity inventory, shows the identities with the most severe open cases, and shows whether your team is resolving identity cases faster than new ones are created. Each feature set also adds its own information:

* ISPM assesses the permissions and configurations of your cloud and SaaS identities. It adds the posture issues to fix first, your admins and overprivileged identities, and your compliance results.
* ITDR detects suspicious behavior by your identities, and assesses Active Directory posture. It adds the threat cases to investigate first, high-risk users, conditional access results, and Active Directory posture issues to fix first.

To open the dashboard, go to **Modules → Identity Security → Overview**. The dashboard is also listed as **Identity Security** on the **Dashboards** page.

Most numbers, rows, and segments on the dashboard link to the page behind them, which opens in a new tab. Individual cases and assets open in a side panel.

### What you get with ISPM and ITDR

Each widget shows only the data your license provides. Some widgets work with either license, and others depend on one license only. If you don't have the license a widget needs, the widget still appears on the dashboard, but instead of data it shows an Inadequate License message.

* ISPM is included with any Cortex XSIAM, Cortex Cloud Runtime Security, Cortex Cloud Posture Security, and Cortex Data Security license.
* ITDR is the Identity Threat Detection and Response add-on for Cortex XSIAM, Cortex Cloud Runtime Security, and Cortex XDR.

#### ISPM only

If you have only ISPM, you see posture data for your cloud and SaaS identities. You get the following widgets:

* **Identity Security Overview**, which shows your connected accounts and applications, an identity inventory summary, open posture cases, and the identities with the most cases against them.
* **Top Posture Issues**, which shows the cloud and SaaS identity misconfigurations that have raised the most issues.
* **Risk Summary**, which shows how many admins and overprivileged identities you have, including how many are inactive and how many of those can reach sensitive data.
* **Compliance Assessments by Score** and **Compliance Standards Status**, which show your compliance assessment results.

#### ITDR only

If you have only ITDR, you see threat and posture data for your on-premises Active Directory identities. You get the following widgets:

* **Identity Security Overview**, which shows your connected accounts and applications, an identity inventory summary, open runtime cases, and the identities with the most cases against them.
* **Top Runtime Cases**, which shows the identity threat cases to investigate first.
* **Top Posture Issues**, which shows the Active Directory misconfigurations that have raised the most issues.
* **Risk Summary**, which shows how many users have a risk score, how many of them are high risk, and how many of those triggered a conditional access policy today.
* **Conditional Access**, which shows how your Cortex ITDR conditional access policies handled authentication attempts over the last 30 days.

#### Both ISPM and ITDR

If you have both ISPM and ITDR, you get every widget on the dashboard. Widgets that work with either license combine their data. For example, **Open Cases** counts both posture and runtime identity cases, and you can filter it to one or the other. **Top Posture Issues** shows cloud, SaaS, and Active Directory posture issues, and the Admins category of **Risk Summary** includes Active Directory admins.

### Roles and scope

To open the dashboard, you need View permission for Dashboards, and View permission for either Identity Security or Identity Security Runtime. To see data in the Identity Security Overview and Risk Summary widgets, you also need View permission for Identity Security Dashboard. The Identity Security Administrator, Identity Security Viewer, Identity Security Runtime Administrator, and Identity Security Runtime Viewer roles include the Identity Security Dashboard permission by default. If you use a custom role, make sure it includes this permission. Without it, you can open the dashboard, but those two widgets show a Permission Required message.

The other widgets need these permissions:

* **Top Runtime Cases:** View permission for Identity Security Runtime.
* **Top Posture Issues:** View permission for Identity Security and for Rules (under Cloud Security).
* **Conditional Access:** View permission for Conditional Access Policy (under Identity Security Runtime).
* **Compliance Assessments by Score** and **Compliance Standards Status:** View permission for Catalog and Assessment Profiles (under Compliance).

All widgets show only the assets, issues, and cases within your scope.

### Data freshness

Every widget except the Identity Security Overview widget is reloaded every 10 minutes by default.

The Identity Security Overview widget is calculated once a day. A single **Last updated** timestamp next to **Connected Applications** shows when the last calculation ran. Changes in your environment, such as a newly connected account, appear only after the next calculation, so the widget's numbers might not match the linked pages, which show live data. Use the widget to spot trends and priorities, and the linked pages to see the current state.

To reload a widget immediately, select its refresh button, which appears at the bottom of the widget when you mouse over the widget. To reload all of them at once, select the dashboard's refresh button in the top right corner. The Identity Security Overview widget doesn't have its own refresh button, and the dashboard's refresh button doesn't reload it.

### What counts as an identity case

Cases appear on the dashboard if they relate to identity:

* **Posture cases** (ISPM, and ITDR for Active Directory) are cases that include at least one issue in the Identity category.
* **Runtime cases** (ITDR) are security cases tagged as Identity Threat or Identity Analytics.

When you follow a link from the dashboard to the **Cases** page, Cortex applies the matching filters for you.

### Identity Security Overview widget

{% hint style="info" icon="note-sticky" %}
This widget is available with ISPM or ITDR.
{% endhint %}

The Identity Security Overview widget runs across the top of the dashboard. The widget has no title, but you can recognize it by the total number of accounts in its top-left corner. Next to the total are the environment filter buttons for cloud, SaaS, and on-premises, with the Identity Summary, Open Cases, and High-Risk Identities sections below. It shows how much of your identity estate Cortex can see, what that estate is made up of, how many identity cases are open, and which identities carry the most risk. It has four sections, and all of them respond to the environment filter at the top of the widget.

#### Environment filter

At the top of the Identity Security Overview widget, you can select one or more of **Cloud**, **SaaS**, and **On-premises**. The selected environments are highlighted, and the sections of the overview widget update to show only data from those environments. The other widgets on the dashboard aren't affected by the filter.

When you select a single environment and then follow a link to an inventory page, the inventory opens on the matching tab (Cloud, SaaS, or On-premises). If you select multiple environments, the inventory opens without an environment tab selected.

#### Accounts and connected applications

This section shows the scope of what Cortex is monitoring. Use it to confirm that Cortex has the coverage you expect. It shows how many accounts you've connected, and how many active providers they belong to. An account here is a connected instance of a provider, such as an AWS account, a Microsoft Entra ID tenant, an Okta organization, or an Active Directory domain. A provider counts as active once Cortex has discovered at least one identity in one of its accounts. Below the totals, provider icons show your active providers. Hover over an icon to see the provider name and its account count. The row shows up to five providers. If you have more, an indicator shows how many more there are, and you can hover over it to see them.

The section counts every account with identities in Cortex, whichever license discovered them. With ISPM, this includes your cloud provider accounts and SaaS applications. With ITDR, it includes your on-premises Active Directory.

If a provider is missing or has fewer accounts than you expect, Cortex isn't discovering identities there, so its risks won't appear anywhere on the dashboard. To fix this, onboard the missing integration by going to **Settings → Data Sources & Integrations** and clicking **+ Add new**.

#### Identity Summary

The **Identity Summary** shows the total number of identities in your environment. Use it to watch for identity sprawl: a sudden jump, especially in non-humans or policies, can point to automation creating credentials that aren't being managed. The total is broken down by type:

* **Humans:** The people who sign into your environments. A person usually has a separate account in each cloud account, SaaS application, and directory, and each account can be local to that provider or federated through your identity provider. Cortex links a person's accounts into a single unified human identity. For example, the same employee's Okta account, Microsoft Entra ID account, and AWS IAM user are counted as one human.
* **Non-humans:** Accounts and credentials used by applications, workloads, and automated processes rather than people. They include:
  * **Service accounts:** Machine identities such as AWS roles, Azure service principals and managed identities, GCP service accounts, bots, and app integrations such as OAuth marketplace add-ons. A service account stays the same identity even when its credentials are rotated.
  * **Secrets:** API keys, API tokens, access keys, and other vendor-issued tokens. Each secret is its own identity, and integrations represented only by a key or token appear here.
* **Agents:** AI agents that have an identity of their own.
* **Groups:** Collections of human and non-human identities, such as teams and user groups. Members inherit the roles and policies granted to the group, and groups can be nested inside other groups.
* **Policies:** The objects a platform uses to grant access, such as AWS and OCI policies, Azure and GCP roles, and SaaS roles, profiles, and permission sets. Policies give access to identities rather than holding it themselves.

Next to the total, an indicator shows how many identities were added in the last 30 days, so you can see how fast your identity estate is growing. It's hidden when no identities were added.

Select a category to open the matching inventory page in a new tab.

#### Open Cases

The **Open Cases** section shows how many identity cases are currently open. Use it to see whether your team is resolving cases faster than new ones are created. Next to the total, a trend percentage compares it with 30 days ago. A line chart shows **Open** versus **Resolved** cases over the last 30 days, with one data point per week. Hover over a data point to see the exact number of open and resolved cases for that specific date.

* **With ISPM:** The section counts posture cases, which are cases that include identity issues, such as misconfigurations and excessive permissions.
* **With ITDR:** The section counts runtime cases, which are cases raised by identity threat detection and identity analytics, and posture cases for your Active Directory identities.
* **With both:** The section counts both types, and you can filter it to show only ISPM or only ITDR cases.

Select the total to open the Cases page in a new tab, filtered to open identity cases. Select a severity to open the Cases page filtered to that severity. The environment selected at the top of the widget isn't applied to the Cases page, so it might show more cases than the section.

#### High-Risk Identities

The **High-Risk Identities** section lists the identities that carry the most risk in your environment. Use it to decide which identities to investigate first. Identities can be unified human identities, non-human identities, or AI agents. Groups and policies aren't listed, because they grant access rather than use it. For an AI agent, the cases counted are those associated with the agent's non-human identity.

The identities you see depend on the cases your license produces. With ITDR, the list includes identities with open identity threat cases. With ISPM, it includes cloud and SaaS identities with open posture cases.

Identities are ranked by the number and severity of their open cases: first by the number of critical cases, then high, then medium, then low, and then by the total number of cases. An identity with one critical case therefore ranks above an identity with several medium cases.

For each identity, the list shows:

* **Trend:** How the identity's position in the list has changed since 30 days ago. Identities that have moved up or are new to the list have collected more severe cases, which might indicate that the identity is compromised or misused.
  * An up arrow and a number: The identity has moved up the list by that many places.
  * A down arrow and a number: The identity has moved down the list by that many places.
  * An equals sign (**=**): The identity's position hasn't changed.
  * An empty cell: The identity is new to the list. It wasn't on the list 30 days ago.
* **Identity:** The identity's name and an icon showing its type. For a unified human identity, a badge next to the name shows how many accounts are linked to it.
* **Cases breakdown:** The identity's open cases, broken down by severity.

You can filter the list from the widget menu with the **Environment contains** filter.

Select an identity to investigate it.

### Top Runtime Cases

{% hint style="info" icon="note-sticky" %}
This widget is available with ITDR.
{% endhint %}

The **Top runtime cases to address** widget lists the 10 highest-scoring open identity threat cases. The score reflects how urgent the case is, so use the widget as your starting point for runtime triage.

For each case, the widget shows the case title, its score, when it was created, and its severity.

Select a case to review its details and start investigating in a side panel. Select **View all** to open the **Cases** page in a new tab, filtered to open identity cases.

### Top Posture Issues

{% hint style="info" icon="note-sticky" %}
This widget is available with ISPM or ITDR. The issues shown depend on your license.
{% endhint %}

The **Top posture issues to address** widget lists up to 10 detection rules with the most open identity posture issues, most issues first. A rule that raises issues in more than one environment appears in a separate row for each environment. Use it as your starting point for fixing identity misconfigurations.

For each row, the widget shows the rule name, the environment (Cloud, SaaS, or On-premises), the severity, and the number of open issues.

Select a row to open the identity **Issues** page in a new tab, filtered to that rule's issues with the status New or In Progress.

### Risk Summary

{% hint style="info" icon="note-sticky" %}
This widget is available with ISPM or ITDR. The categories shown depend on your license.
{% endhint %}

The **Risk Summary** widget shows how many identities fall into a risk category, and how many of those also have additional risk factors, such as being inactive or having access to sensitive data. The counts reflect the current state of your environment.

With ISPM, you see the **Admins** and **Overprivileged identities** categories. With ITDR, you see the **Users at risk** category. With both, you see all three. Use the category selector to switch between categories. If you have only ITDR, there's only one category, so the selector is hidden.

Each category shows three bars, listed below from left to right. Each bar counts a subset of the bar before it.

#### Users at risk

1. **Users at risk:** Active Directory users with a risk score today.
2. **High risk:** Users at the high risk level.
3. **Triggering CAP:** High-risk users who triggered a Cortex ITDR conditional access policy today.

#### Admins

Admins are identities with administrative permissions in your cloud and SaaS environments. If you also have ITDR, Active Directory admins are included. An identity can get admin permissions through a group membership, an inherited role, or a broad policy, not only through your administrators group. In Active Directory, an identity counts as an admin if it belongs to a privileged group, directly or through nested groups. For SaaS identities, each integration decides who's an admin from the application's own roles, admin flags, or permission sets.

1. **Admins:** All admins.
2. **Inactive admins:** Admins that are inactive. An identity is considered inactive if it has had no activity for more than 90 days.
3. **Admins with access to sensitive data:** Inactive admins with access to sensitive data.

Select a bar to open the All Identities inventory in a new tab, filtered to the identities in that bar.

#### Overprivileged identities

Overprivileged identities are AWS, Azure, and GCP identities that hold a policy granting overly broad access, such as wildcard permissions or powerful built-in roles. The policy can be attached to the identity or defined inline on it. Being overprivileged doesn't mean the identity has used those permissions. Humans, non-human identities, service accounts, IAM groups, and external identity providers and accounts can all be overprivileged. Identities from other cloud providers, SaaS, and on-premises environments aren't counted.

A policy grants overly broad access in these cases:

* **AWS:** An Allow statement grants a full wildcard action (`*`), a service-level wildcard action (such as `s3:*`), or access to a wildcard resource (`*`). Statements with a condition are ignored, unless the condition is `aws:SecureTransport` or `s3:TlsVersion`.
* **Azure:** A role definition with wildcard actions is assigned at management group or subscription level.
* **GCP:** The Owner, Editor, or Viewer role, or an allow-listed service agent role, is bound at the organization, folder, or project level.

The bars show:

1. **Overprivileged identities:** All overprivileged identities.
2. **Overprivileged and inactive:** Overprivileged identities that are inactive. An identity is considered inactive if it has had no activity for more than 90 days.
3. **Identities with access to sensitive data:** Overprivileged, inactive identities with access to sensitive data.

Select a bar to open the All Identities inventory in a new tab, filtered to the identities in that bar.

{% hint style="info" icon="note-sticky" %}
**Note:** The inventory might list more identities than the Overprivileged identities bar you selected. The bar doesn't count identities that have no name, but the inventory includes them.
{% endhint %}

### Conditional Access

{% hint style="info" icon="note-sticky" %}
This widget is available with ITDR.
{% endhint %}

The **Conditional Access Attempts** widget shows how your Cortex ITDR conditional access policies handled authentication attempts over the last 30 days. Use it to check that your policies are working as intended and to spot unusual activity. The widget shows the total number of attempts, with a trend percentage compared with the previous 30 days.

A multi-series line chart shows attempts over time by outcome:

* **Allow:** The authentication was allowed without additional checks.
* **MFA:** The user had to complete multi-factor authentication.
* **Block:** The authentication was blocked.

Results from policies in Monitor mode, which only simulate their effect, aren't included.

Hover over a data point to see the time and the number of attempts.

A sudden spike in **Block** or **MFA** attempts can indicate an attack, such as password spraying.

### Compliance widgets

{% hint style="info" icon="note-sticky" %}
These widgets are available with ISPM.
{% endhint %}

The two compliance widgets show the results of the compliance assessments in your tenant. They include all compliance assessments, not only identity-related ones, so they reflect your overall compliance posture. Use them to track audit readiness and to find the standards with the lowest scores.

#### Compliance Assessments by Score

The **Compliance Assessments by Score** widget is a donut chart that splits your compliance assessments into those scoring **Over 50%** and those scoring **Up to 50%**. Results that weren't assessed aren't included.

#### Compliance Standards Status

The **Compliance Standards Status** widget shows the compliance standards with the lowest scores. For each standard, it shows the standard's name and icon, its compliance score, and how many rules were assessed, which helps you weigh the score.

Select a card to open its assessment in the **Compliance Center**, in a new tab. To open the main Compliance Center page, select **Compliance center**.
