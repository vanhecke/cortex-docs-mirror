---
description: >-
  Learn how the Endpoint DLP dashboard in Cortex shows where sensitive data
  leaves your endpoints and whether Endpoint DLP covers them.
---

# Endpoint DLP dashboard

The dashboard answers two questions at a glance: where sensitive data is at risk right now, and whether Endpoint DLP is working across the organization. The dashboard only displays data. It doesn't change data-in-motion rules, endpoint policies, or DLP issues, and its widgets don't link to other pages. To act on what you see, go to the issues table, your data-in-motion rules, or your endpoint policies.

#### Requirements

* Endpoints run Windows or macOS with Cortex agent 9.1 or later.
* Endpoint DLP is included in the endpoint policy applied to the endpoint. Endpoints without DLP in their policy appear as not covered.
* For web enforcement, the Cortex browser extension is installed on the endpoint through endpoint policy or mobile device management (MDM).

#### Open the dashboard

1. Go to **Dashboards & Reports** > **Dashboards**.
2. From the dashboard list, select **Endpoint DLP**.

#### Data sources

The **Endpoint DLP** dashboard combines three types of data that Cortex agents report. The following table describes each data source and the widgets that use it.

| Data source              | What the data contains                                                                                                                                                                                      | Widgets that use the data                                                                                                                                                                                                                            |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| DLP issues               | An issue is created when a data-in-motion rule matches. Each issue records the severity, the action taken (blocked or reported), the channel and destination, the matched data profiles, and the file size. | <ul><li>Total DLP unresolved issues</li><li>Top egress vectors by issues</li><li>Top sensitive data profiles</li><li>Data-in-Motion total volume</li><li>Data-in-Motion daily volume</li><li>Total blocked actions</li><li>Blocked actions</li></ul> |
| Endpoint DLP status      | Each Cortex agent reports whether DLP is part of the endpoint policy applied to the endpoint.                                                                                                               | <ul><li>DLP endpoints coverage</li><li>Web enforcement coverage</li></ul>                                                                                                                                                                            |
| Browser extension status | Each Cortex agent reports whether the Cortex browser extension is installed on the endpoint. By default, the agent reports this status every hour.                                                          | <ul><li>Web enforcement coverage</li></ul>                                                                                                                                                                                                           |

#### Data refresh and timeframe

* **Refresh:** The dashboard data updates once a day. The dashboard header shows whether the data is current (for example, **Data is up to date**). For real-time incident response, use the **Issues** table.
* **Timeframe:** Use the **Select** timeframe picker to choose the period for issue-based widgets (24 hours, 7 days, or 30 days). The timeframe applies to the widgets based on DLP issues. The timeframe doesn't apply to **DLP endpoints coverage** or **Web enforcement coverage**. Those two widgets show endpoint status as of the latest daily refresh.

### Widget details

| Widget                           | What it shows                                                                                                                                                                                                              | How to use it                                                                                                                                                                                                 |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Total DLP unresolved issues**  | The number of unresolved DLP issues, broken down by severity. The count includes issues created in the selected timeframe.                                                                                                 | Shows the triage backlog and which severities need attention first. To triage issues, go to the **Issues** table and filter for unresolved DLP issues.                                                        |
| **DLP endpoints coverage**       | The number of eligible endpoints with Endpoint DLP in their policy and without it. Eligible endpoints run Windows or macOS with Cortex agent 9.1 or later.                                                                 | Shows coverage gaps. Endpoints without DLP in their policy aren't inspected. Sensitive data can leave those endpoints without a DLP issue. Add Endpoint DLP to the policy applied to uncovered endpoints.     |
| **Web enforcement coverage**     | The number of endpoints with DLP in their policy, including how many have the Cortex browser extension installed.                                                                                                          | Shows which DLP endpoints can't inspect web uploads. Without the extension, Endpoint DLP doesn't inspect uploads to web apps. Deploy the extension through endpoint policy or mobile device management (MDM). |
| **Top egress vectors by issues** | The channels and destinations that generate the most DLP issues in the selected timeframe. An egress vector can be USB storage, a specific local application, a specific web app or web category, or a network file share. | Shows where to focus rule tuning. When a channel or destination generates many reported issues, consider moving its matching data-in-motion rule from **Report** to **Block**.                                |
| **Top sensitive data profiles**  | Up to 10 data profiles, ranked by their percentage of DLP issues in the selected timeframe. One issue can match more than one data profile.                                                                                | Shows which sensitive data types are most often at risk. Use the ranking to decide which profiles need stricter rules or actions.                                                                             |
| **Data-in-Motion total volume**  | The total size of files in DLP issues in the selected timeframe. It includes blocked and reported issues, whether resolved or unresolved. The unit scales with the total, such as GB or TB.                                | Shows the scale of sensitive data movement. It includes blocked transfers, so it represents attempted movement, not only data that left the endpoint.                                                         |
| **Data-in-Motion daily volume**  | The total file size in DLP issues for each day.                                                                                                                                                                            | Shows spikes that can indicate bulk data movement. Review issues from spike days in the **Issues** table.                                                                                                     |
| **Total blocked actions**        | The number of DLP issues where Endpoint DLP blocked the transfer, whether resolved or unresolved, in the selected timeframe. A percentage indicator shows the change in blocked actions.                                   | Shows the effect of DLP enforcement. Use the total to report how many transfers of sensitive data Endpoint DLP stopped.                                                                                       |
| **Blocked actions**              | The number of blocked transfers for each day.                                                                                                                                                                              | Shows how enforcement changes over time. A rise after a rule change confirms blocking. A sudden spike without a rule change can indicate unusual user activity that needs investigation.                      |

### Empty states

* If no endpoints report DLP coverage, the whole **Endpoint DLP** dashboard shows an empty state with an action to start using Endpoint DLP.
* Each widget shows its own empty state when it has no data for the selected timeframe.
