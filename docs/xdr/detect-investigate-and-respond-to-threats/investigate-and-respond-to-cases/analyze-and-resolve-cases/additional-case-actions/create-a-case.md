# Create a case

Path: Cortex XDR Documentation > Detect, investigate, and respond to threats > Investigate and respond to cases > Analyze and resolve cases > Additional case actions > Create a case
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/analyze-and-resolve-cases/additional-case-actions/create-a-case
Products: cortex-xdr
Summary: Create a case to track a security investigation.
> **Note:** ### Note
>
> **Note:** To create a case manually, you must have View/Edit permission for **Cases and Issues** selected under **Settings** → **Configurations** → **Access Management** → **Roles** → **Components** → **Cases & Issues**.

You can create a case directly from the **Cases** page.

1. On the **Cases** page click **New Case**.
2.  Under **Case Details**, specify the case domain, name, severity, and (Optional) assignee and description.

    The severity of a manually generated case cannot be low.

    > **Note:**
> Notes- You can assign a case to a single domain only, and you cannot change the assigned domain. For more information, see [Case and issue domains](../../overview-of-cases/case-and-issue-domains.md).
> - If you are creating an initiative, see [Create an initiative](../../create-an-initiative.md).

3.  (Optional) Under **Case Fields**, select custom case fields.

    Cortex XSIAM validates the **Host IP**, **Local IP**, and **Remote IP** fields.

    If you select **Set fields as default for new \<domain> domain cases**, the custom case fields that are configured are saved for all users. When a user next creates a case for the same domain, these fields are automatically configured instead of the default field set.

    To reset the custom fields to the system default, click **Restore Default Field Set**.
4.  Under **Issue Details**, select the issues to link to the case, or create a new issue.

    > **Note:**
> TipThe issues that you link to a case can be linked to multiple cases, and the issue domains do not need to match the case domain.

5.  Under **Issue Fields**, define the following:

    > **Note:**
> NoteThis option is only relevant for certain domains.

    * MITRE ATT\&CK tactics and techniques to assign to the case.
    * Custom issue fields.
6.  (Optional) Under **Playbook**, specify playbook run settings. By default, a playbook is run **Automatically by trigger**.

    > **Note:**
> NoteThis option is only relevant for certain domains.

7.  Click **Create new case**.

    Each case creation generates one issue. The name, the severity, and the description of the generated issue mirrors the name, the severity, and the description of the case.

    > **Note:**
> NoteYou can't attach files to manually created cases.

After case creation you can link and unlink issues from the case, as required. For more information, see [Link or unlink issues from a case](../../investigate-issues/link-or-unlink-issues-from-a-case.md).
