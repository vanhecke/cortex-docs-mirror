# Create a case

Path: Cortex Cloud Runtime Security > Cases and issues > Analyze and resolve cases > Additional case actions > Create a case
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/analyze-and-resolve-cases/additional-case-actions/create-a-case
Products: cortex-cloud-runtime, cortex-cloud
Summary: Create a case to investigate related security activity.
> **Note:** ### Note
>
> **Note:** To create a case manually, you must have View/Edit permission for **Cases and Issues** selected under **Settings** → **Configurations** → **Access Management** → **Roles** → **Components** → **Cases & Issues**.

You can create a case directly from the **Cases** page.

1. On the **Cases** page click **New Case**.
2.  Under **Case Details**, specify the name, severity, and (Optional) description.

    The severity of a manually generated case cannot be low.

    > **Note:**
> Notes- You can assign a case to a single domain only, and you cannot change the assigned domain. For more information, see [Case and issue domains](../../overview-of-cases/case-and-issue-domains.md).
> - If you are creating an initiative, see [Create an initiative](../../create-an-initiative.md).

3.  Under **Issue Details**, select the issues to link to the case, or create a new issue.

    > **Note:**
> TipThe issues that you link to a case can be linked to multiple cases, and the issue domains do not need to match the case domain.

4.  Under **Issue Fields**, define the following:

    > **Note:**
> NoteThis option is only relevant for certain domains.

    * MITRE ATT\&CK tactics and techniques to assign to the case.
    * Custom issue fields.
5.  (Optional) Under **Playbook**, specify playbook run settings. By default, a playbook is run **Automatically by trigger**.

    > **Note:**
> NoteThis option is only relevant for certain domains.

6.  Click **Create new case**.

    Each case creation generates one issue. The name, the severity, and the description of the generated issue mirrors the name, the severity, and the description of the case.

    > **Note:**
> NoteYou can't attach files to manually created cases.

After case creation you can link and unlink issues from the case, as required. For more information, see [Link or unlink issues from a case](../../investigation-and-response/investigate-issues/link-or-unlink-issues-from-a-case.md).
