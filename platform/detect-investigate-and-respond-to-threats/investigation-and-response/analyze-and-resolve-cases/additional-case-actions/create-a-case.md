# Create a case
> Create Cortex cases manually and link or create associated issues.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/analyze-and-resolve-cases/additional-case-actions/create-a-case, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/analyze-and-resolve-cases/additional-case-actions/create-a-case, cortex-cloud-posture-management/cases-and-issues/analyze-and-resolve-cases/additional-case-actions/create-a-case, cortex-cloud-runtime-security/cases-and-issues/analyze-and-resolve-cases/additional-case-actions/create-a-case, cortex-agentix/detect-investigate-and-respond-to-threats/investigation-and-response/analyze-and-resolve-cases/additional-case-actions/create-a-case

[only XSIAM XDR CLOUD-RT AGENTIX]

**Note:**
To create a case manually, you must have View/Edit permission for **Cases and Issues** selected under **Settings** → **Configurations** → **Access Management** → **Roles** → **Components** → **Cases & Issues**.

[/only]

[only XSIAM]

In Cortex XSIAM, you can create a case directly from the **Cases** page.

[/only]

[only CLOUD-PM]

**Note:**
**Note**

To create a case manually, you must have View/Edit permission for **Cases and Issues** selected under **Settings** → **Configurations** → **Access Management** → **Roles** → **Components** → **Cases & Issues**.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

You can create a case directly from the **Cases** page.

[/only]

[only XSIAM XDR]

1. On the **Cases** page click **New Case**.
2.  Under **Case Details**, specify the case domain, name, severity, and (Optional) assignee and description.

[/only]

[only CLOUD-PM CLOUD-RT AGENTIX]

1. On the **Cases** page click **New Case**.
2.  Under **Case Details**, specify the name, severity, and (Optional) description.

[/only]

    The severity of a manually generated case cannot be low.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

### Notes

- You can assign a case to a single domain only, and you cannot change the assigned domain. For more information, see [Case and issue domains](../../overview-of-cases/case-and-issue-domains.md).

- If you are creating an initiative, see [Create an initiative](../../create-an-initiative.md).

[/only]

[only AGENTIX]

### Note
You can assign a case to a single domain only, and you cannot change the assigned domain. For more information, see [Case and issue domains](../../overview-of-cases/case-and-issue-domains.md).

[/only]

[only XSIAM XDR AGENTIX]

3.  (Optional) Under **Case Fields**, select custom case fields.

    Cortex validates the **Host IP**, **Local IP**, and **Remote IP** fields.

    If you select **Set fields as default for new \<domain> domain cases**, the custom case fields that are configured are saved for all users. When a user next creates a case for the same domain, these fields are automatically configured instead of the default field set.

    To reset the custom fields to the system default, click **Restore Default Field Set**.
4.  Under **Issue Details**, select the issues to link to the case, or create a new issue.

[/only]

[only CLOUD-PM CLOUD-RT]

3.  Under **Issue Details**, select the issues to link to the case, or create a new issue.

[/only]

### Tip
The issues that you link to a case can be linked to multiple cases, and the issue domains do not need to match the case domain.

[only XSIAM XDR AGENTIX]

5.  Under **Issue Fields**, define the following:

[/only]

[only CLOUD-PM CLOUD-RT]

4.  Under **Issue Fields**, define the following:

[/only]

### Note
This option is only relevant for certain domains.

[only XSIAM XDR AGENTIX]

    * MITRE ATT\&CK tactics and techniques to assign to the case.
    * Custom issue fields.
6.  (Optional) Under **Playbook**, specify playbook run settings. By default, a playbook is run **Automatically by trigger**.

[/only]

[only CLOUD-PM CLOUD-RT]

    * MITRE ATT\&CK tactics and techniques to assign to the case.
    * Custom issue fields.
5.  (Optional) Under **Playbook**, specify playbook run settings. By default, a playbook is run **Automatically by trigger**.

[/only]

### Note
This option is only relevant for certain domains.

[only XSIAM XDR AGENTIX]

7.  Click **Create new case**.

[/only]

[only CLOUD-PM CLOUD-RT]

6.  Click **Create new case**.

[/only]

    Each case creation generates one issue. The name, the severity, and the description of the generated issue mirrors the name, the severity, and the description of the case.

### Note
You can't attach files to manually created cases.

After case creation you can link and unlink issues from the case, as required. For more information, see [Link or unlink issues from a case](../../investigate-issues/link-or-unlink-issues-from-a-case.md).
