---
description: >-
  Learn how the Endpoint DLP dashboard in Cortex shows where sensitive data
  leaves your endpoints and whether Endpoint DLP covers them.
tags:
  - cortex-xdr
---

# Endpoint DLP dashboard

The Endpoint DLP dashboard answers two questions at a glance: where sensitive data is at risk right now, and whether Endpoint DLP is working across the organization. The dashboard only displays data and doesn't change data-in-motion rules, endpoint policies, or DLP issues. Its widgets don't link to other pages, so to act on what you see, go to the **Issues** table, your data-in-motion rules, or your endpoint policies.

### Open the dashboard

1. Go to **Dashboards & Reports** > **Dashboards**.
2. From the dashboard list, select **Endpoint DLP**.
3. In **Select timeframe**, choose an option: **24 hours**, **7 days**, or **30 days**. The timeframe applies only to widgets based on DLP issues.

{% hint style="info" %}
The dashboard data updates once a day. The dashboard header shows whether the data is current (for example, **Data is up to date**). For real-time incident response, use the **Issues** table.
{% endhint %}

### Check Endpoint DLP coverage

The coverage widgets use the endpoint DLP status and browser extension status that each Cortex XDR agent reports. By default, the agent reports the browser extension status every hour. The coverage widgets show endpoint status as of the latest daily refresh, and the timeframe picker doesn't change them.

The following table describes each coverage widget and the action to take.

| Widget                       | What it shows                                                                                                                                                  | Recommended action                                                                                                                                                           |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **DLP endpoints coverage**   | The number of eligible endpoints with Endpoint DLP in their policy and without it. Eligible endpoints run Windows or macOS with Cortex XDR agent 9.1 or later. | Endpoints without DLP in their policy aren't inspected, so sensitive data can leave them without a DLP issue. Add Endpoint DLP to the policy applied to uncovered endpoints. |
| **Web enforcement coverage** | The number of endpoints with DLP in their policy, including how many have the Cortex browser extension installed.                                              | Without the extension, Endpoint DLP doesn't inspect uploads to web apps. Deploy the extension through endpoint policy or MDM.                                                |

{% hint style="info" %}
The coverage widgets show data only for endpoints that are currently connected to Cortex. Disconnected endpoints aren't included in the coverage counts.
{% endhint %}

### Find where sensitive data is at risk

The risk widgets use DLP issues from the selected timeframe. A DLP issue is created when a data-in-motion rule matches. Each issue records the severity, the action taken (blocked or reported), the channel and destination, the matched data profiles, and the file size.

The following table describes each risk widget and how to act on it.

| Widget                                                              | What it shows                                                                                                                                                                                          | Recommended action                                                                                                                                                                                                                    |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Total DLP unresolved issues**                                     | The number of unresolved DLP issues, broken down by severity.                                                                                                                                          | Start triage with the highest severities. Go to the **Issues** table and filter for unresolved DLP issues.                                                                                                                            |
| **Top egress vectors by issues**                                    | The channels and destinations that generate the most DLP issues. An egress vector can be USB storage, a specific local application, a specific web app or web category, or a network file share.       | Focus rule tuning on the top vectors. When a vector generates many reported issues, consider moving its matching data-in-motion rule from **Report** to **Block**.                                                                    |
| **Top sensitive data profiles**                                     | Up to 10 data profiles, ranked by their percentage of DLP issues. One issue can match more than one data profile.                                                                                      | Decide which data profiles need stricter rules or actions.                                                                                                                                                                            |
| **Data-in-Motion total volume** and **Data-in-Motion daily volume** | The total size of files in DLP issues, and that total for each day. The volume includes blocked and reported issues, whether resolved or unresolved. The unit scales with the total, such as GB or TB. | Gauge how much sensitive data users attempted to move. The volume includes blocked transfers, not only data that left the endpoint. Spikes can indicate bulk data movement, so review issues from spike days in the **Issues** table. |

### Measure DLP enforcement

The enforcement widgets count DLP issues from the selected timeframe where Endpoint DLP blocked the transfer, whether the issue is resolved or unresolved.

The following table describes each enforcement widget and how to act on it.

| Widget                    | What it shows                                                                                | Recommended action                                                                                                                                                    |
| ------------------------- | -------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Total blocked actions** | The number of blocked transfers. A percentage indicator shows the change in blocked actions. | Report how many transfers of sensitive data Endpoint DLP stopped.                                                                                                     |
| **Blocked actions**       | The number of blocked transfers for each day.                                                | A rise after a rule change confirms that blocking works. A sudden spike without a rule change can indicate unusual user activity, so investigate the matching issues. |
