# Update issue fields
> Use CLI commands to update issue fields and statuses through commands, scripts, or playbooks in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
Other versions: AGENTIX `update-issue-fields.md`
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/issue-investigation-actions/update-issue-fields, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/investigate-issues/issue-investigation-actions/update-issue-fields, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/investigate-issues/issue-investigation-actions/update-issue-fields, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/investigate-issues/issue-investigation-actions/update-issue-fields

[only XSIAM CLOUD-PM CLOUD-RT]

You can update issue fields by running the `setIssue` and `setIssueStatus` commands in the CLI, in a script, or a playbook task in Cortex.

[/only]

[only XDR]

You can update issue fields by running the `setIssue` and `setIssueStatus` commands in the CLI, in a script, or a playbook task.

[/only]

You can run CLI commands in the **War Room**. When you start typing the CLI provides the available options and if you select an enum field, the CLI provides the available values.

**Note:**
**RBAC permissions**

To change issues fields, you must have **View/Edit** permission for **Cases and Issues** and the relevant sub permission. For example, to change the severity of an issue the **Change Severity** sub permission is required. This permission is enabled by default for roles with **View/Edit** permission for **Cases and Issues**.

### setIssue

Use the `setIssue` command to update the values of standard and custom issue fields, such as severity, tags, or custom drop downs. The supported fields are presented in the list of arguments.

**CLI example**

You can change the issue severity to `high`:

```
!setIssue severity=high
```

**Warning:**
### Important

Do not use the `setIssue` command to assign an owner to an issue. The legacy `owner` field is deprecated and will not update the issue assignee in Cortex. To assign or change the user assigned to an issue, use the `!core-update-issue` command.

### core-update-issue

Use the `core-update-issue` command for system-level updates, including assigning users and linking issues to cases.

* **Assign an issue**\
  You can assign an issue to an analyst using the analyst's email address.\
  CLI example\
  `!core-update-issue ids=${issue.id} assigned_user_mail="analyst@abc.com"`
* **Link an issue**\
  You can link an unassigned issue to an existing case.\
  CLI example\
  `!core-update-issue ids=${issue.id} case_id="12345"`

[only XSIAM CLOUD-PM CLOUD-RT]

### setIssueStatus

[/only]

[only XDR]

### SetIssueStatus

[/only]

Sets the status or resolution value for an issue. This command supports the `status` argument, which presents a list of status and resolution type values. The selected status is set in the `custom_status` field.

If you specify a resolution status, the issue is closed and the `resolution_status` and `closeReason` fields are updated to the same value as the `custom_status` field. If you specify a New, Reopened, or Under Investigation status, the issue remains open and the `resolution_status` and `closeReason` fields are empty.

[only XSIAM XDR]

**Note:**
#### Tip

[/only]

You can create custom issue statuses and resolution reasons, and use the `setIssueStatus` command to set these custom statuses for issues.

[only CLOUD-PM]

**Note:**
**Tip:** You can create custom issue statuses and resolution reasons, and use the `setIssueStatus` command to set these custom statuses for issues.

[/only]

[only XSIAM CLOUD-PM]

For example, when a user starts investigating an issue, the issue status is automatically changed from **New** to **Under Investigation**. In some cases, it is useful to create an interim status, such as **Triage**. After you create the custom status, the new status will be available for selection. To create a custom status, follow the instructions in [Create custom case statuses and resolution reasons](../../../../configure-cortex-xsiam/customize-cases-and-issues/create-custom-case-statuses-and-resolution-reasons.md).

[/only]

[only XDR]

For example, when a user starts investigating an issue, the issue status is automatically changed from **New** to **Under Investigation**. In some cases, it is useful to create an interim status, such as **Triage**. After you create the custom status, the new status will be available for selection. To create a custom status, follow the instructions in Create custom case statuses and resolution reasons.

[/only]

[only XSIAM XDR CLOUD-PM]

#### Examples of using the setIssueStatus command in the CLI

The following examples show how to run the `setIssueStatus` command in the CLI. You can run CLI commands in the **War Room**. When you start typing, the CLI provides the available options and if you select an enum field, the CLI provides the available values.

[/only]

[only XSIAM XDR]

*   To change the issue status to `Resolved - Known Issue`, run

[/only]

[only XSIAM]

    ```
    !setIssueStatus status="Resolved - Known Issue"
    ```
*   To change the issue status to custom status `Triage`, run

    ```
    !setIssueStatus status=Triage
    ```

    You must create a custom status before you can select it.

[/only]

[only XDR]

    ```programlisting
    !setIssueStatus status="Resolved - Known Issue"
    ```
*   To change the issue status to custom status `Triage`, run

[/only]

[only CLOUD-RT]

**Note:**
**Tip:** You can create custom issue statuses and resolution reasons. Use `setIssueStatus` to set these statuses for issues.

For example, an investigation changes an issue from **New** to **Under Investigation**. You can create an interim status, such as **Triage**. Review [Resolution reasons for cases and issues](../../../../cases-and-issues/analyze-and-resolve-cases/resolve-the-case/resolution-reasons-for-cases-and-issues.md) before creating a custom status.

**Example**\
The following examples show how to run the `setIssueStatus` command in the CLI. You can run CLI commands in the War Room. When you start typing, the CLI provides the available options and if you select an enum field, the CLI provides the available values.

[/only]

[only CLOUD-PM CLOUD-RT]

*   To change the issue status to `Resolved - Known Issue`, run:

    ```programlisting
    !setIssueStatus status="Resolved - Known Issue"
    ```
*   To change the issue status to custom status `Triage`, run:

[/only]

[only XDR CLOUD-PM CLOUD-RT]

    ```programlisting
    !setIssueStatus status=Triage
    ```

[/only]

[only XDR]

    Note
You must create a custom status before you can select it.

[/only]

[only CLOUD-PM CLOUD-RT]

**Note:**
You must create a custom status before you can select it.

[/only]

[only XSIAM XDR CLOUD-PM]

#### Example of using the setIssueStatus command in a playbook

[/only]

[only CLOUD-RT]

**Example**

[/only]

The following example shows how the `setIssueStatus` command can be used in a playbook task. In this example, the task sets a custom issue status (Triage). The custom issue status was created before setting up the playbook.
