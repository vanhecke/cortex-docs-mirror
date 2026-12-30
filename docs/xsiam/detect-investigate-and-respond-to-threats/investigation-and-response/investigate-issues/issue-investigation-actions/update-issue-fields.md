# Update issue fields

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Investigation and response > Investigate issues > Issue investigation actions > Update issue fields
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/issue-investigation-actions/update-issue-fields
Products: cortex-xsiam
Summary: Use CLI commands to update issue fields and statuses through commands, scripts, or playbooks in Cortex XSIAM.
You can update issue fields by running the `setIssue` and `setIssueStatus` commands in the CLI, in a script, or a playbook task in Cortex XSIAM.

You can run CLI commands in the **War Room**. When you start typing the CLI provides the available options and if you select an enum field, the CLI provides the available values.

> **Note:** **RBAC permissions**
>
> **Note:** To change issues fields, you must have **View/Edit** permission for **Cases and Issues** and the relevant sub permission. For example, to change the severity of an issue the **Change Severity** sub permission is required. This permission is enabled by default for roles with **View/Edit** permission for **Cases and Issues**.

### setIssue

Use the `setIssue` command to update the values of standard and custom issue fields, such as severity, tags, or custom drop downs. The supported fields are presented in the list of arguments.

**CLI example**

You can change the issue severity to `high`:

```
!setIssue severity=high
```

> **Warning:** ### Important
>
> **Warning:** Do not use the `setIssue` command to assign an owner to an issue. The legacy `owner` field is deprecated and will not update the issue assignee in Cortex XSIAM. To assign or change the user assigned to an issue, use the `!core-update-issue` command.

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

### setIssueStatus

Sets the status or resolution value for an issue. This command supports the `status` argument, which presents a list of status and resolution type values. The selected status is set in the `custom_status` field.

If you specify a resolution status, the issue is closed and the `resolution_status` and `closeReason` fields are updated to the same value as the `custom_status` field. If you specify a New, Reopened, or Under Investigation status, the issue remains open and the `resolution_status` and `closeReason` fields are empty.

> **Note:** #### Tip
>
> **Note:** You can create custom issue statuses and resolution reasons, and use the `setIssueStatus` command to set these custom statuses for issues.
>
> **Note:** For example, when a user starts investigating an issue, the issue status is automatically changed from **New** to **Under Investigation**. In some cases, it is useful to create an interim status, such as **Triage**. After you create the custom status, the new status will be available for selection. To create a custom status, follow the instructions in [Create custom case statuses and resolution reasons](../../../../configure-cortex-xsiam/customize-cases-and-issues/create-custom-case-statuses-and-resolution-reasons.md).

#### Examples of using the setIssueStatus command in the CLI

The following examples show how to run the `setIssueStatus` command in the CLI. You can run CLI commands in the **War Room**. When you start typing, the CLI provides the available options and if you select an enum field, the CLI provides the available values.

*   To change the issue status to `Resolved - Known Issue`, run

    ```
    !setIssueStatus status="Resolved - Known Issue"
    ```
*   To change the issue status to custom status `Triage`, run

    ```
    !setIssueStatus status=Triage
    ```

    > **Note:**
> You must create a custom status before you can select it.

#### Example of using the setIssueStatus command in a playbook

The following example shows how the `setIssueStatus` command can be used in a playbook task. In this example, the task sets a custom issue status (Triage). The custom issue status was created before setting up the playbook.

[image: setAlertStatus_playbook_example.png]
