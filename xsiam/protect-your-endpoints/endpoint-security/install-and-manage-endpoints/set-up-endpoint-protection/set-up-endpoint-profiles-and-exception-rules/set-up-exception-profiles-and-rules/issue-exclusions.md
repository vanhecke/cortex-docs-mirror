---
description: >-
  Manage issue exclusions to suppress selected endpoint security issues in
  Cortex XSIAM.
tags:
  - cortex-xsiam
---

# Issue exclusions

{% hint style="info" %}
**Required RBAC permissions**

* To view the **Issue Exception & Exclusion Rules** page you must have one of the following permissions:
  * At least **View** permission to **Exception Configuration > Issue Exclusions**.
  * View permission to **Exception Configuration > Exception Management Admin**.
* To create issue exclusions, you must have **View/Edit** permission **Exception Configuration > Issue Exclusions.**

For more information, see [Issue Exclusions permissions](../../../../../../reference-and-developer-docs/role-based-access-control/exceptions-configuration-permissions/issue-exclusions-permissions).
{% endhint %}

An Issue Exclusion is a rule that contains a set of issue match criteria for issues that you want to suppress in Cortex XSIAM. You can add an Issue Exclusion rule from scratch, or base the exclusion on issues that you investigate in a case. After you create an exclusion rule, Cortex XSIAM excludes the issues that match the criteria from cases and search query results, and no longer saves any of the matching issues that are generated in the future. If you select to apply the policy to historic results as well as future alerts, Cortex XSIAM displays the historic alerts as unavailable.

{% hint style="info" %}
### Note

* The agent continues to generate excluded issues on the endpoint, but they are not saved or displayed in Cortex XSIAM. Configuration of an issue exclusion does not remove or delete any of the logs that would have triggered the issue notification.
* You can also set up issue exceptions by creating global endpoint policy exceptions. For more information, see [Add a global endpoint policy exception](#UUID-7f8ab5bb-a9e1-9a16-acbf-13dfea5763bb).
* Cortex XSIAM supports exclusion of up to 100,000 issues.
{% endhint %}

### **Navigate to the Issue Exception & Exclusion Rules page**

The navigation path depends on your tenant configuration. Take one of the following paths:

* **Settings** → **Issue Exception & Exclusion**
* **Settings** → **Exception Management** → **Issue Exception & Exclusion**

Open the **Exclusion Rules** tab to see all configured issue exclusion rules.

{% hint style="info" %}
This page also includes the Exception Rules tab. To view exception rules you must have at least **View** permission for **Exception Management Admin**.
{% endhint %}

#### Exclusion rules reference table

The following table describes both the default fields and additional optional fields that you can add to the exclusions rules table, and lists the fields in alphabetical order.

<table><thead><tr><th width="200.9998779296875">Field</th><th>Description</th></tr></thead><tbody><tr><td><img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-c6b6b2f14c7423dbf3125f9808e33a5fb26dab66%2F11468e1befc00db3b0c88f2b1dffb70e40e07f1127a736143f9eb7bdc48aa526.png?alt=media" alt="check-box.png"></td><td>Checkbox to select one or more issue exclusions on which you want to perform actions.</td></tr><tr><td>Backward Scan Status</td><td>Exclusion policy status for historic data, either enabled if you want to apply the policy to previous issues, or disabled if you don’t want to apply the policy to previous issues.</td></tr><tr><td>Comment</td><td>Administrator-provided comment that describes the purpose or reason for the exclusion policy.</td></tr><tr><td>Description</td><td>Text summary of the policy that displays the match criteria.</td></tr><tr><td>Exclusion ID</td><td>Rule ID</td></tr><tr><td>Modification Date</td><td>Date and time when the exclusion policy was created or modified.</td></tr><tr><td>Name</td><td>Descriptive name provided to identify the exclusion policy.</td></tr><tr><td>Policy ID</td><td>Unique ID assigned to the exclusion policy.</td></tr><tr><td>Status</td><td>Exclusion policy status, either enabled or disabled.</td></tr><tr><td>User</td><td>User that last modified the exclusion policy.</td></tr><tr><td>User Email</td><td>The administrative user's email address.</td></tr></tbody></table>
