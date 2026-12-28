---
description: >-
  Keep new issues of the same risk out of an initiative while existing issues
  are fixed.
tags:
  - cortex-cloud
  - appsec
---

# Stop an initiative's risk from returning

An AppSec initiative tracks the removal of one risk, such as exposed secrets, by a target date. While developers fix the issues already in the initiative, new code can add more issues of the same risk. The initiative shows these additional issues as **Last Added** on each snapshot. As long as **Last Added** stays above `0`, the initiative cannot reach its goal.

An AppSec policy stops new issues at the source. The policy checks code when developers push, open a pull request, or run a CI build, and blocks the change if it contains the risk. Developers fix the issue before it reaches the codebase, so it never joins the initiative.

This guide shows how to create an AppSec policy that blocks the same risk your initiative tracks, and how to confirm in the initiative that the policy works.

**Reference links**: See [manage-appsec-initiatives](manage-appsec-initiatives "mention")). For AppSec policies, see [create-a-policy](../../unified-application-security-policies/tenant-ui-workflow/create-a-policy "mention").

### Prerequisites

* An AppSec initiative for the risk. Note the **Detection Method** value you selected on its **Scope** step. You use this value to choose the policy settings. See [manage-appsec-initiatives](manage-appsec-initiatives "mention")
* The `AppSec Admin` role, or a custom role with policy management permission. See [unified-application-security-policies](../../unified-application-security-policies "mention")
*   Cortex Cloud scanning set up where you want to block. A policy can block a push, a pull request, or a CI build only if Cortex Cloud scans it. Set up the scan on the initiative's repositories:

    | To block                                 | Set up                                                                | Policy trigger       |
    | ---------------------------------------- | --------------------------------------------------------------------- | -------------------- |
    | A push, before it reaches the repository | The Cortex Cloud pre-receive hook                                     | **Pre-Receive Scan** |
    | A pull request, before it is merged      | A version control system (VCS) integration with pull request scanning | **PR Scan**          |
    | A CI build                               | A Cortex Cloud CI scan in the build pipeline                          | **CI Code Scan**     |

    To check that pull request or CI scanning is set up, open the **Pull Request Scans** or **CI Scans** page under **Application Security > Scans**, and look for recent scans of the initiative's repositories. If none appear, the policy cannot block there, even with a block action.

### Look up the policy settings for your initiative

When you create an initiative, you filter issues by scanner using **Detection Method**. A policy filters findings by scanner using **Finding Type**. To block the same risk the initiative tracks, the policy must filter on the same scanner. The two filters name each scanner differently. Use the following table to find the **Finding Type** that matches your initiative's **Detection Method**, and the **Policy type** that offers it.

| Initiative **Detection Method**   | Policy type                             | Policy **Finding Type**         | Where the policy can block                           |
| --------------------------------- | --------------------------------------- | ------------------------------- | ---------------------------------------------------- |
| **CAS Secret Scanner**            | **Code & Image scanners**               | **Secrets**                     | Push (**Block**), pull request (**Block PR**)        |
| **CAS CVE Scanner**               | **Code & Image scanners**               | **Vulnerabilities**             | Pull request (**Block PR**), CI build (**Block CI**) |
| **IaC Scanner**                   | **Code & Image scanners**               | **IaC Misconfigurations**       | Pull request (**Block PR**)                          |
| **CAS License Scanner**           | **Code & Image scanners**               | **License Issues**              | Pull request (**Block PR**), CI build (**Block CI**) |
| **Package Operational Risk**      | **Code & Image scanners**               | **Operational Risks**           | Pull request (**Block PR**), CI build (**Block CI**) |
| **CAS Malicious Package Scanner** | **Code & Image scanners**               | **Malicious Package**           | Pull request (**Block PR**), CI build (**Block CI**) |
| **SAST Scanner**                  | **Code & Image scanners**               | **Code Weaknesses**             | Cannot block                                         |
| **DAST Scanner**                  | **Code & Image scanners**               | **Dynamic application testing** | Cannot block                                         |
| **CI/CD Risks**                   | **CI/CD Configuration and Attestation** | **CI/CD Risks**                 | Cannot block                                         |
| **CAS Attestation Scanner**       | **CI/CD Configuration and Attestation** | **Attestation**                 | Cannot block                                         |
| **CAS Drift Scanner**             | **Drift detection scanner**             | **IaC Drift**                   | Cannot block                                         |

If the last column shows **Cannot block**, no policy can stop this risk before it reaches the code. The policy can only scan periodically and create issues for new findings. **Last Added** for these initiatives does not fall when you create a policy.

No policy can prevent a newly disclosed CVE in a package you already use, or findings from third-party scanners. These keep adding issues to an initiative even with a blocking policy.

### Create an AppSec policy

Create an AppSec policy as described in [create-a-policy](../../unified-application-security-policies/tenant-ui-workflow/create-a-policy "mention"). Use the following settings so the policy covers the same issues as the initiative:

| Policy wizard step | Setting            | Value                                                                                                                                                |
| ------------------ | ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **General**        | **Policy type**    | The **Policy type** from the table in [#look-up-the-policy-settings-for-your-initiative](#look-up-the-policy-settings-for-your-initiative "mention") |
| **Conditions**     | **Finding Type**   | The **Finding Type** from the same table                                                                                                             |
| **Conditions**     | **Backlog Status** | **New**                                                                                                                                              |
| **Conditions**     | **Severity**       | The severities in the initiative filter, if the initiative filters by severity                                                                       |
| **Scope**          | **Asset Types**    | The business applications in the initiative filter, if any                                                                                           |
| **Scope**          | **Asset Groups**   | The asset groups in the initiative filter, if any                                                                                                    |

**Backlog Status** **New** limits the policy to findings detected after the Cortex scanner was first enabled for the repository. Developers aren't blocked by older issues, which the initiative already tracks.

Match the initiative filter exactly. A policy that covers more than the initiative blocks findings the initiative does not track. A policy that covers less lets tracked issues through.

### Enable blocking in stages

Blocking a risk that developers introduce often can stop many pull requests and builds at once. Turn blocking on gradually:

1. Start with report actions: **PR Comment**, **CLI Report**, or **Report**. Developers see new findings, and nothing is blocked.
2. Review the volume with the owning teams on the **Pull Request Scans** and **CI Scans** pages.
3. Add **Block PR**, **Block CI**, or **Block**. For vulnerabilities, a grace period suspends blocking for a set number of days. See [Reference E: Grace period logic and configuration](https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/unified-application-security-policies/references/reference-e-grace-period-logic-and-configuration).

### Check that the policy stops new issues

The policy works when developers can no longer add new issues of the risk to the code. Check two things: that the policy blocks changes, and that the initiative stops gaining issues. The initiative takes a snapshot every 24 hours, so wait at least one day after you turn on blocking before you check.

### Confirm that the policy blocks

Navigate to **Modules > Application Security > AppSec Policies**, and select the policy's row to open the policy side card. Under the **Efficiency** section, check the block counters: **PR Blocks**, **CI Code Blocks**, **CI Image Blocks**, and **Pre-Receive Blocks**. Each counter shows a total and the last seven days.

* A counter above `0` means the policy stopped at least one change.
*   If the counter is `0` , the policy has not blocked anything yet. Check these in order:

    | Check                                       | How                                                                                                                                               | If this is the cause                                                                         |
    | ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
    | The scan runs on the repositories           | Go to Application Security > Scans and on the **Pull Request Scans** or **CI Scans** page, look for recent scans of the initiative's repositories | Set up the scan. See [#prerequisites](#prerequisites "mention")                              |
    | The policy blocks, and does not only report | In the policy side card, check that the policy has **Block PR**, **Block CI**, or **Block**                                                       | Add the block action. See [#enable-blocking-in-stages](#enable-blocking-in-stages "mention") |
    | The policy settings match the initiative    | Compare the policy's **Finding Type**, **Severity**, and scope with the table in [#create-the-policy](#create-the-policy "mention")               | Edit the policy to match                                                                     |

    If all three checks pass, no pull request, build, or push since you turned on blocking contained the risk. You don't need to change anything.

### Confirm that the initiative stops growing

1. Go to **Modules > Application Security > AppSec Initiatives**, and select the initiative.
2. In the graph, hover over each snapshot point since you turned on blocking, and read **Last Added**. **Result:** **Last Added** is `0`.\
   **Note**: For a vulnerability initiative, **Last Added** can stay above `0`, because no policy blocks newly disclosed CVEs in packages that are already in the code. For a vulnerability initiative, rely on the block counters in [#confirm-that-the-policy-blocks](#confirm-that-the-policy-blocks "mention").
3. If **Last Added** is above `0`, click **View last added issues** next to **Last Added** to see the added issues. If the added issues come from new code, run the checks in [#confirm-that-the-policy-blocks](#confirm-that-the-policy-blocks "mention").
4. When the initiative is resolved, keep the policy enabled, so the risk does not return.
