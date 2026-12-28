---
description: Link each code issue to the developers whose commits introduced it.
tags:
  - cortex-cloud
  - appsec
---

# Contributors as assets

Contributor attribution links each code issue to the developers whose commits introduced the affected code. Use it to answer two questions:

* Who introduced this code issue?
* Which code issues did this developer introduce?

Attribution records who committed the code. It does not assign issues, notify developers, rank developers, or score developer risk. For terms used in this guide, see [reference-a-key-terms](contributors-as-assets/references/reference-a-key-terms "mention").

### Prerequisites

* At least one VCS data source is onboarded, and periodic scans have been completed on its repositories
* Your role grants access to the Issues table and to assets (Without access to issues, the severity counts in the contributor panel are displayed but can't be selected)

### Step 1: Find the contributor

Use the entry point that matches what you already know.

{% tabs %}
{% tab title="Option A: Start from a code issue" %}
Use this option to find who introduced one issue.

1. Go to **Supply Chain Security** (or Application Security) > **Issues** and select an issue.
2. Select the collaborator's name. The contributor panel opens without leaving the Issues table.

If the name is followed by (not found) or reads unknown, the issue is not attributed. See [reference-d-when-attribution-fails](contributors-as-assets/references/reference-d-when-attribution-fails "mention").
{% endtab %}

{% tab title="Option B: Browse all collaborators" %}
Use this option to look up a developer by name.

1. Go to **Inventory > All Assets > Identity Security > Humans**.\
   The **All Unified Human Identities page** opens.
2. In **View by**, select **Human Identities**. Contributor's code issues are counted per collaborator.

For more information on the distinction between types of human identities, [Cortex Cloud Identity Security](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/cortex-cloud-identity-security "mention").

3. Filter by **Provider**, for example GitHub.
4. Select the collaborator.\
   The table lists every collaborator from the provider, not only contributors.
{% endtab %}

{% tab title="Option C: Start from a codebase" %}
Use this option to see who works on a repository, VCS organization, or business application.

1. Go to **Inventory > All Assets > Repositories**, **Business Applications**, or **VCS Organizations**, and open the asset.
2. Select the **Identity** tab, then select a collaborator.
{% endtab %}
{% endtabs %}

### Step 2: Review the contributor panel

When selecting a collaborator from the table, the side panel opens, displaying additional information.

1. Check Email, Team Membership, and User Type to identify the developer and their team.
2. Find Contributor's code issues. It shows the number of open code issues attributed to the developer, by severity.

If Contributor's code issues is missing, the collaborator is not a contributor. For every panel field and summary state, see [reference-b-contributor-panel-fields](contributors-as-assets/references/reference-b-contributor-panel-fields "mention").

### Step 3: List the contributor's code issues

1. In the Contributor's code issues field of the side panel, select a **severity count**.\
   The **All Issues** table opens in a new browser tab, filtered by Code Git Contributors, the selected severity, and status not Resolved.
2. Remove the Severity filter to see all open issues attributed to the developer.
3. To include resolved issues, also remove the status filter.

The summary and the table both exclude resolved issues. To see resolved issues, remove the status filter from the table.

The summary counts only issues attributed to this collaborator. The table filters by the collaborator's email, so it also lists issues attributed to other collaborators with the same email.

### Limitations

* Commits made with an email address not registered to a VCS account are not attributed
* A developer with accounts in several VCS organizations has a separate collaborator, and a separate summary, for each. Under Unified Identities, accounts that share an email appear as one identity
* No per-contributor list of repositories or applications is available. Use the asset's Identity tab instead
* No contributor risk score, ranking, or leaderboard is available
* Collaborators are not enriched with identity provider data, such as manager or department
* Non-human VCS identities, such as app installations and access tokens, are not inventoried
