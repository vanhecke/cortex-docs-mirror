# Configure the issue exception approval workflow
> Configure Cortex issue exception approvals by managing approvers and enabling or disabling approval requirements.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/customize-cases-and-issues/create-issue-exceptions/configure-the-issue-exception-approval-workflow, cortex-xdr/configure-cortex-xdr/customize-cases-and-issues/create-issue-exceptions/configure-the-issue-exception-approval-workflow, cortex-cloud-posture-management/cases-and-issues/customize-cases-and-issues/create-issue-exceptions/configure-the-issue-exception-approval-workflow, cortex-cloud-runtime-security/cases-and-issues/customize-cases-and-issues/create-issue-exceptions/configure-the-issue-exception-approval-workflow, cortex-agentix/configure-cortex-agentix/cases-and-issues-configuration/create-issue-exceptions/configure-the-issue-exception-approval-workflow

The following sections describe how to add or delete issue exception approvers and how to disable the issue exception approval workflow entirely, so that exception rules can be created without approvals.

[only XSIAM]

## Add issue exception rule approvers in Cortex XSIAM

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

## Add issue exception rule approvers

[/only]

[only XSIAM XDR CLOUD-PM CLOUD-RT]

An exception rule approver must be added to the list of approvers in the system before an exception rule request can be sent to them. Exception approvers are not required to be Cortex users. When you add a new approver to the list, that approver is sent an email notification indicating that they have been added to the approver list.

[/only]

[only AGENTIX]

An exception rule approver must be added to the list of approvers in the system before an exception rule request can be sent to them. Exception approvers are not required to be \<product> users. When you add a new approver to the list, that approver is sent an email notification indicating that they have been added to the approver list.

[/only]

You can not be the approver of your own issue exception rule request.

**Warning:**
### Prerequisite

You must have Exception Approver Admin permission to add or delete approvers.

1. Navigate to Settings>Configurations>Server Settings and scroll down to the Exception Management section.
2. Enter the approver’s name and email address, and then click Add New Approver.

The system will send the approver an email indicating that they have been added as an exception rule approver.

[only XSIAM]

## Delete an issue exception rule approver in Cortex XSIAM

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

## Delete an issue exception rule approver

[/only]

Consider the following restrictions when deleting issue exception rule approvers from the approver list:

* When the approval workflow is enabled, you cannot delete an approver if they are the only approver in the list. You must add a second approver before you can delete an approver.
* If an approver is linked to active or pending issue exception rules, you must disable those rules before you can delete the approver.

**Warning:**
### Prerequisite

You must have Exception Approver Admin permission to add or delete approvers.

How to delete an issue exception rule approver

1. Navigate to **Settings** → **Configurations** → **Server Settings** and scroll to the **Exception Management** section.
2. Under **List of Approvers**, click the **X** next to the approvers name to delete them from the list.
3. **Save** the update.

[only XSIAM]

## Disable the issue exception approval workflow in Cortex XSIAM

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

## Disable the issue exception approval workflow

[/only]

Disable the issue exception approval workflow to allow issue exceptions to be created without an approval.

**Warning:**
### Prerequisite

You must have the Exception Approver Admin permission to disable or re-enable the issue exception approval workflow.

1. Navigate to **Settings** → **Configuration** → **General** → **Server Settings** and scroll to the **Exception Management** section.
2. Toggle Off **Approval Required**.

You can re-enable the issue exception approval workflow by toggling on Approval Required.
