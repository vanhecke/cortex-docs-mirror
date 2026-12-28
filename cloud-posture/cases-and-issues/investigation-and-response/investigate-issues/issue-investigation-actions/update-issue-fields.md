---
description: Update fields on one or more issues.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Update issue fields

You can update issue fields by running the `setIssue` and `setIssueStatus` commands in the CLI, in a script, or a playbook task in Cortex Cloud.

You can run CLI commands in the **War Room**. When you start typing the CLI provides the available options and if you select an enum field, the CLI provides the available values.

{% hint style="info" %}
**RBAC permissions**

To change issues fields, you must have **View/Edit** permission for **Cases and Issues** and the relevant sub permission. For example, to change the severity of an issue the **Change Severity** sub permission is required. This permission is enabled by default for roles with **View/Edit** permission for **Cases and Issues**.
{% endhint %}

### setIssue

Use the `setIssue` command to update the values of standard and custom issue fields, such as severity, tags, or custom drop downs. The supported fields are presented in the list of arguments.

**CLI example**

You can change the issue severity to `high`:

```
!setIssue severity=high
```

{% hint style="warning" %}
### Important

Do not use the `setIssue` command to assign an owner to an issue. The legacy `owner` field is deprecated and will not update the issue assignee in Cortex Cloud. To assign or change the user assigned to an issue, use the `!core-update-issue` command.
{% endhint %}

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

You can create custom issue statuses and resolution reasons, and use the `setIssueStatus` command to set these custom statuses for issues.

{% hint style="info" %}
**Tip:** You can create custom issue statuses and resolution reasons, and use the `setIssueStatus` command to set these custom statuses for issues.

For example, when a user starts investigating an issue, the issue status is automatically changed from New to Under Investigation. In some cases, it is useful to create an interim status, such as Triage. After you create the custom status, the new status will be available for selection. To create a custom status, follow the instructions in [Create custom case statuses and resolution reasons](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/configure-cortex-xsiam/customize-cases-and-issues/create-custom-case-statuses-and-resolution-reasons).
{% endhint %}

#### Examples of using the setIssueStatus command in the CLI

The following examples show how to run the `setIssueStatus` command in the CLI. You can run CLI commands in the War Room. When you start typing, the CLI provides the available options and if you select an enum field, the CLI provides the available values.

*   To change the issue status to `Resolved - Known Issue`, run:

    ```programlisting
    !setIssueStatus status="Resolved - Known Issue"
    ```
*   To change the issue status to custom status `Triage`, run:

    ```programlisting
    !setIssueStatus status=Triage
    ```

{% hint style="info" %}
### Note

You must create a custom status before you can select it.
{% endhint %}

#### Example of using the setIssueStatus command in a playbook

<figure><img src="https://1107972533-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FHpcayc1yGiwVhvGJ7DK1%2Fuploads%2Fgit-blob-a01c1d22da005efa7abf8ebe50e34eb70fa542f3%2FScreenshot%202026-07-27%20at%2022.14.01.png?alt=media" alt=""><figcaption></figcaption></figure>

The following example shows how the `setIssueStatus` command can be used in a playbook task. In this example, the task sets a custom issue status (Triage). The custom issue status was created before setting up the playbook.
