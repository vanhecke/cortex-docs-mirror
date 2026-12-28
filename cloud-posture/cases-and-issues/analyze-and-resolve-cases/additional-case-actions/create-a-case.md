---
description: Create a case for a security investigation.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Create a case

{% hint style="info" %}
**Note**

To create a case manually, you must have View/Edit permission for **Cases and Issues** selected under **Settings** → **Configurations** → **Access Management** → **Roles** → **Components** → **Cases & Issues**.
{% endhint %}

You can create a case directly from the **Cases** page.

1. On the **Cases** page click **New Case**.
2.  Under **Case Details**, specify the name, severity, and (Optional) description.

    The severity of a manually generated case cannot be low.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Notes</strong></p><ul><li>You can assign a case to a single domain only, and you cannot change the assigned domain. For more information, see <a href="../../overview-of-cases/case-and-issue-domains">Case and issue domains</a>.</li><li>If you are creating an initiative, see <a href="../../create-an-initiative">Create an initiative</a>.</li></ul></div>
3.  Under **Issue Details**, select the issues to link to the case, or create a new issue.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Tip</strong></p><p>The issues that you link to a case can be linked to multiple cases, and the issue domains do not need to match the case domain.</p></div>
4.  Under **Issue Fields**, define the following:

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>This option is only relevant for certain domains.</p></div>

    * MITRE ATT\&CK tactics and techniques to assign to the case.
    * Custom issue fields.
5.  (Optional) Under **Playbook**, specify playbook run settings. By default, a playbook is run **Automatically by trigger**.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>This option is only relevant for certain domains.</p></div>
6.  Click **Create new case**.

    Each case creation generates one issue. The name, the severity, and the description of the generated issue mirrors the name, the severity, and the description of the case.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>You can't attach files to manually created cases.</p></div>

After case creation you can link and unlink issues from the case, as required. For more information, see [Link or unlink issues from a case](../../investigation-and-response/investigate-issues/link-or-unlink-issues-from-a-case).
