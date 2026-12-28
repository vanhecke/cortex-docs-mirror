---
description: >-
  Create an initiative for an AppSec risk, set a target date, and monitor
  progress through snapshots.
tags:
  - cortex-cloud
  - appsec
---

# Manage AppSec initiatives

Create an AppSec initiative for each Application Security risk you want to remove by a target date. To set one up, you choose the risk and filter the initiative to it with the **Detection Method** filter. You then set the target date and follow the snapshots to check that progress is on track.

An initiative can hold up to 10,000 issues. Cortex Cloud takes a snapshot every 12 hours, and you can take one manually two hours after the last successful snapshot. A tenant can have up to 500 open initiatives.

### Prerequisites

* **License**: The Cortex Cloud Application Security add-on license
* **Permissions**: **View/Edit** permission for **Cases and Issues**, under **Settings > Configurations > Access Management > Roles > Components > Cases & Issues**.
* **Case domains**: The **Initiative** and **Posture** case domains in your access scope
* **Scope**: An access scope that covers every application you want the initiative to cover. The initiative contains only issues within the access scope of the user who saves its filter. See [Access scope and initiatives](https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cases-and-issues/overview-of-cases/case-initiatives#access-scope-and-initiatives)
* **Enabled scanner**: The scanner for the risk is enabled on every repository you want the initiative to cover. A repository that is not scanned produces no issues, so it looks clean. See [coverage](../../coverage "mention")

### Create an AppSec initiative

Track one type of risk per initiative. One type of risk keeps progress readable, and keeps the initiative under the limit of 10,000 issues. If the risk has more than 10,000 issues, narrow the initiative by **Severity**, or create one initiative per business application. Find the risk, and note the **Detection Method** value to select when you create the initiative - see [#reference-risks-and-associated-detection-method](#reference-risks-and-associated-detection-method "mention").

1. Go to **Modules > Application Security > AppSec Initiatives**, and click **New initiative**.\
   The **Domain** is predefined as **Initiative**.
2. On the **Details** step of the wizard.
   1. Enter the **Name**, **Description**, and **Severity**.
   2. In **Initiative ETA**, select the target completion date. Cortex Cloud creates a Resolution SLA rule that tracks whether the initiative is on schedule.
   3. Click **Next**.
3. On the **Scope** step.
   1. Add the **Detection Method** filter, and select the value for the risk you want to remove. See [#reference-risks-and-associated-detection-method](#reference-risks-and-associated-detection-method "mention") for details.
   2. Optional: To track the risk in part of the organization only, add **Business Application Names** or **Asset Groups**.
   3. If the grid shows **Issues exceed the 10K limit**, narrow the filter by **Severity**, **Business Application Names**, or **Asset Groups**. If you save anyway, the first snapshot fails and the initiative has no issues.
   4. Click **Next**.
4. On the **Summary** step, review your entries, and click **Save**.

**Result:** Cortex Cloud adds the matching open issues to the initiative and takes the first snapshot.

### Verify the initiative

1. On the **AppSec Initiatives** page, select the initiative.
2. Check that the snapshot ran. The status line shows **Last snapshot:** with a time. **Taking snapshot** means the first snapshot is still running.
3. Check that the initiative's issues come from the scanner you selected in **Detection Method**.
4. Troubleshoot:
   * **Snapshot Failed:** The filter matches more than 10,000 issues. Click **Edit Filter**, and narrow the filter by **Severity**, **Business Application Names**, or **Asset Groups**
   * **Zero issues:** Check AppSec coverage for the repositories. If the scanner covers the repositories, the filter is too narrow

### Track progress

Track whether the risk is shrinking and whether the initiative will meet its target date.

1. On the **AppSec Initiatives** page, check the initiative against its target date. The **Resolution SLA** and **Resolution Timer** columns show the initiative against its **Initiative ETA**.
2. Select the initiative, and review its progress:
   1. **Last snapshot**: the time of the most recent snapshot.
   2. **Overall Progress**: resolved issues as a percentage of all issues in the initiative.
   3. **Total Open Issues**: the issues still open.
3. In the graph, select **24H**, **1W**, or **1M**, and read the trend. Each point is one snapshot, and snapshots are taken 24 hours apart.
   * The red line shows **Open Issues**. A falling line means more issues were resolved than added
   * The teal line shows **Resolved Issues**. A rising line means issues are being fixed
4. Hover over a snapshot point to see what changed since the previous snapshot. The tooltip shows **Open Issues**, **Resolved Issues**, **Total Issues**, **Last Added**, and **Last Resolved**. A falling red line can still hide new issues. For example, a snapshot with **Last Resolved** 6 and **Last Added** 3 lowers **Open Issues** by only 3.
5. If **Last Added** is above 0 across many snapshots, the same risk keeps entering your code. Block the risk at PR or CI scan with an AppSec policy. See [stop-an-initiatives-risk-from-returning](stop-an-initiatives-risk-from-returning "mention").

### Edit and resolve an AppSec initiative

Edit and resolve an AppSec initiative like any initiative. See [Edit an initiative](https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cases-and-issues/create-an-initiative#edit-an-initiative).

* When you edit the filter, keep the **Detection Method** filter. Without the filter, the initiative takes in cloud posture issues
* Before you resolve the initiative as **Completed**, confirm that the scanner still covers every repository in the initiative. A repository that is no longer scanned stops producing issues, so it looks fixed. See [coverage](../../coverage "mention").
* Resolve the initiative as **Missed** when the target date passed before the goal was met

### Reference: Risks and associated detection method

| Risk                             | Detection Method                                                                         |
| -------------------------------- | ---------------------------------------------------------------------------------------- |
| Exposed credentials              | **CAS Secret Scanner**                                                                   |
| Exploitable open-source packages | **CAS CVE Scanner**                                                                      |
| Insecure infrastructure as code  | **IaC Scanner**                                                                          |
| Risky or non-compliant packages  | **CAS License Scanner**, **CAS Malicious Package Scanner**, **Package Operational Risk** |
| Code weaknesses                  | **SAST Scanner**                                                                         |
| Dynamic application findings     | **DAST Scanner**                                                                         |
| CI/CD risks                      | **CI/CD Risks**                                                                          |
| IaC drift                        | **CAS Drift Scanner**                                                                    |
