---
description: >-
  Create Cortex AgentiX case timers and SLAs to track performance and response
  goals.
tags:
  - cortex-agentix
---

# Create case timers and SLAs

To help you to monitor and assess your key performance indicators (KPIs), you can create SLAs at the case level. Case SLAs provide the ability to track KPIs, obtain real-time insights into operational performance, and ensure alignment with established objectives.

Case SLAs are based on case timer fields. When a case matches the defined criteria, the timer starts running. If the timer field is linked to an SLA, Cortex AgentiX tracks the progress of the case in relation to the SLA.

To track your SLAs on the **Cases** page, add the timer and SLA fields to the table layout, or create a custom layout with SLA fields. Note that the timer field counts forward, and the SLA field counts backwards.

{% hint style="warning" %}
### Prerequisite

Before you can create a case SLA, you must first create a timer field. A timer field can be associated with a single case SLA.
{% endhint %}

<details>

<summary>Create a case timer</summary>

Take the following steps to create a case timer field:

1. Go to **Settings** → **Configurations** → **Object Setup** → **Case** and open the **Fields** tab.
2. Click **New Field**.
3. Under **Field Type**, select **Timer**.
4. Type a field name.
5. Under **Tooltip**, enter a description to pop-up when you hover over the field.
6.  Under **Case Filter**, click **Set Filter** and define the subset of cases for which the timer will be activated. For example, you can define timers for specific domains or case source types.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>If you edit this filter after creation, the timer and associated SLA will be removed from any case that no longer qualifies, even if the timer is already running.</p></div>
7. Under **Conditions**, add filters that define when the timer will start and end. To add a pause condition to the timer, click **Pause** and define the pause criteria.
8. Under **When case is reopened**, select the action that you want Cortex AgentiX to take.
9. Click **Save**.

**Example**

The following timer measures the amount of time a security case is waiting in **New** status before an analyst starts investigating.

| Field                 | Value                                               |
| --------------------- | --------------------------------------------------- |
| Field Type            | Timer                                               |
| Field Name            | Security case response                              |
| Tooltip               | Measure time from case opening to analyst response. |
| Cases Filter          | Case Domain = Security                              |
| Start when            | Status = New                                        |
| End when              | Status = Under Investigation                        |
| When case is reopened | Reset timer                                         |

</details>

<details>

<summary>Create a case SLA</summary>

Take the following steps to create a case SLA. You can set up multiple goals for an SLA.

1. Go to **Settings** → **Configurations** → **Object Setup** → **Cases** and open the **Fields** tab.
2. Click **New Field**.
3. Under **Field Type**, select **SLA**.
4. Type a name to identify the SLA.
5. Under **Tooltip**, enter a description to pop-up when you hover over the field.
6. Under **Timer**, select the timer field with which to associate the SLA.
7.  Under **Goals**, click **Add SLA Goal**.

    The default goal applies to all cases that meet the filter criteria specified in the timer field. You can set up addition goals that apply to subsets of the defined cases.
8. In the SLA goal, type a goal name and set filter criteria.
9. In the **Days**, **Hours**, or **Minutes** fields, define the time conditions for to the SLA goal.
10. Arrange the SLA goals by dragging them in order of goal priority.
11. Click **Save**.

**Example**

The following SLA field sets goals for analyst response times for security cases with Critical and High severity. This SLA is based on the timer field created in the previous example. Because the timer field is set up with the filter **Case Domain = Security**, this SLA will apply to security cases only.

The first SLA goal applies to security cases with a severity level of **Critical**. The SLA specifies that an analyst must respond to critical severity cases within one hour.

The second SLA goal applies to security cases with a severity level of **High**. The SLA specifies that an analyst must respond to high severity cases within two hours.

| Field      | Value                                                                                                   |
| ---------- | ------------------------------------------------------------------------------------------------------- |
| Field Type | SLA                                                                                                     |
| Field Name | Security case response SLA                                                                              |
| Tooltip    | Measure time from case opening to analyst response.                                                     |
| Timer      | Security case response                                                                                  |
| Goals      | <ul><li>Name: Critical severity cases</li><li>Minutes: 60</li><li>Filter: severity = Critical</li></ul> |
|            | <ul><li>Name: High severity cases</li><li>Minutes: 120</li><li>Filter: severity = High</li></ul>        |

</details>

<details>

<summary>Display timer and SLA fields in the Cases page</summary>

After creating new timer and SLA fields, you can add them to the **Cases** table layout and view them in the **Cases** detailed view:

* In the **Cases** table view, add the timer and SLA fields to the **Layout** tab in the **Table Setting Menu**.
*   In the **Cases** detailed view, use the **Sort By** field to filter the cases list by the SLA field. Details of the SLA are shown in the list.

    In addition, you can create a custom case layout with a new tab displaying SLA fields. For more information, see [Case layouts](../case-layouts).

</details>

<details>

<summary>Example of SLA and timer fields</summary>

**Example**

This example is based on the fields created in the previous procedures:

* The **Security case response** timer field displays the number of minutes since case creation. When the case status moves from **New** to **Under Investigation**, the timer stops.
* The **Security case response SLA** field starts counting backwards to show the remaining time to meet the SLA. If the field is shown in red with a minus time, the SLA is breached.
  * For case 001, the critical severity case has been in **New** status for 5 minutes. An analyst must respond within the remaining 55 minutes.
  * For case 002, the high severity case has been in **New** status for 20 minutes. An analyst must respond within the remaining 1 hour and 40 minutes.
  * For case 003, an analyst did not respond within 60 minutes and therefore the SLA was breached. The **Security case response SLA** field displays a minus value and a red icon.

| Case ID | Severity | Security case response | Security case response SLA                                                                                                                                                                                                                                                              |
| ------- | -------- | ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 001     | Critical | 5m                     | 55m 25s ![SLA\_timer.png](https://404732257-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FocwvgxtzkvBHMLbPsZuG%2Fuploads%2Fgit-blob-ad96902e8b99e8d7af95d5aee4162c48d3b403a3%2F8c42f4f7ff9c318df77a0345840f347e7bfac5aaa0c2de519fcc6c5524825311.png?alt=media)    |
| 002     | High     | 20m                    | 1h 40m 30s ![SLA\_timer.png](https://404732257-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FocwvgxtzkvBHMLbPsZuG%2Fuploads%2Fgit-blob-ad96902e8b99e8d7af95d5aee4162c48d3b403a3%2F8c42f4f7ff9c318df77a0345840f347e7bfac5aaa0c2de519fcc6c5524825311.png?alt=media) |
| 003     | Critical | 65m                    | - 5m 23s ![SLA\_breach.png](https://404732257-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FocwvgxtzkvBHMLbPsZuG%2Fuploads%2Fgit-blob-6320e10f587f889d23c82cd7f35ab57d02503a87%2F38bfa9547a4b3d99cabafa1aec2a175182764972c8d5e8fa2e6f00319816ac60.png?alt=media)  |

</details>

<details>

<summary>Additional considerations</summary>

Consider the following information when working with timer and SLA fields:

* When a case is resolved, the timer calculation stops.
* Updating timer logic affects open and new cases. Therefore, the timer and associated SLA will be removed from any case that no longer qualifies, even if the timer is already running.
* If you delete a timer field, the SLA associated to the timer is also deleted.

</details>

### **Update case timer and SLA fields**

You can update case timer and SLA fields by running the following CLI command in the War Room:

```programlisting
!RefreshIncidentDynamicCustomFields
```
