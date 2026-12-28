---
description: Review and act on a policy from its side card.
tags:
  - cortex-cloud
  - appsec
---

# View and manage policy details

Select a policy row in the table to open the policy side card. The side card displays:

* **Policy configuration summary**: Name, description, policy type, conditions, scope, triggers, and actions
* **Exceptions**: The active exception rules that apply to the policy. This includes approved, unexpired rules attached to the policy, and approved, unexpired rules that apply to all Application Security policies. Pending, rejected, and expired rules are not listed. Up to five rules are shown by name. Select **View all** to open the **Posture Policy Exception** page, filtered to the rules attached to this policy in any status plus the active global rules. The section does not appear when no exception rules apply. See [appsec-policy-exceptions](appsec-policy-exceptions "mention")
* **Efficiency metrics**: Open Issues (total and last seven days), PR Blocks, CI Code Blocks, CI Image Blocks, and Pre-Receive Blocks (each as a total and for the last seven days). Each counter appears only when the policy enables the matching action. When the platform capped issue creation for the policy, the Efficiency section also shows a High Issue Volume or Daily issue limit reached banner
* **Editor metadata**: Created by, modified by, creation date, and last modified date

**View policy-driven issues**

* Select **Open Issues** under **Efficiency** from the policy side card to redirect to the All Issues table under the Application Issues module
* Navigate to the issues table filtered by the policy name

The issues table is filtered by the issues created by the selected policy.Unified Application Security Policies create issues in the consolidated **All** AppSec Issues table. Navigate to **Modules** → **Application Security** → **Issues** → **All**.

The **All Issues** table applies the following default filters:

* **Code Scan Source**: **Branch** (except for the Malware tab)
* **Status !** = **resolved**
* **Excluded** = **No**

**Blocking policy visibility in scan tables**

To view how blocking policies surface in scan results, navigate to **Modules** → **Application Security** → **Scans**. The Pull Request Scans and CI Scans tables display blocking policy information:

| Column              | Description                                                     |
| ------------------- | --------------------------------------------------------------- |
| Blocking Policies   | Names of all policies that triggered a block action on the scan |
| Blocking Policy IDs | IDs of all policies that triggered a block action on the scan   |

Surfacing these results enables you to trace which policy blocked a specific PR or CI pipeline and navigate to the policy configuration for review or adjustment.

**Monitor issue creation against platform limits**

The platform limits how many AppSec issues policies can create per day. When a policy reaches the limit, the platform caps issue creation for that policy and shows a banner.

| Banner                               | Location                                       | Meaning                                                                                                           | Recommended response                                                                                                                   |
| ------------------------------------ | ---------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **Daily AppSec issue limit reached** | Above the policies table                       | A number of policies, out of the total, capped issue creation because of the platform limit                       | Select **View Capped Policies** (or **View Capped Policy**) to filter the table to the capped policies, then refine each capped policy |
| **High Issue Volume**                | **Efficiency** section of the policy side card | The number of findings that matched the policy, and a statement that issue creation was capped by platform limits | Edit the policy and narrow the conditions or scope to reduce noise and focus on high-priority risks                                    |
| **Daily issue limit reached**        | **Efficiency** section of the policy side card | The number of findings that matched the policy, and the smaller number of issues that were created                | Edit the policy and narrow the conditions or scope, so that the issues the policy creates are the ones worth remediating               |

The side-card banners cannot be dismissed. A policy shows one side-card banner at a time.

**Manage existing policies**

* **Edit a policy**: Select the policy row and select **Edit** from the actions menu. The policy wizard opens in edit mode with the current configuration pre-populated. Out-of-the-box (OOTB) policies have limited editability, only the status (enable/disable) and certain trigger configurations can be modified
* **Enable/Disable a policy**: Select the policy row and select **Enable** or **Disable** from the actions menu. Disabled policies stop evaluating findings. Enabling a previously disabled policy resumes evaluation during the next scan cycle
* **Duplicate a policy**: Select the policy row and select **Duplicate** from the actions menu. The wizard opens with the source policy configuration pre-populated and a new name. Duplication is available only for policies marked as clonable
*   **Delete a policy**: Select the policy row and select **Delete** from the actions menu

    <div data-gb-custom-block data-tag="hint" data-style="warning" class="hint hint-warning"><h3>Caution</h3><p>Deleting a policy closes all issues created by that policy during the next periodic scan. This action cannot be undone. Consider disabling the policy instead of deleting the policy to preserve issue history.</p></div>
