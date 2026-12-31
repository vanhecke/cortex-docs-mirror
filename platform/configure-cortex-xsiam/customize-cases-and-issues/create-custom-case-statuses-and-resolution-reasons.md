# Create custom case statuses and resolution reasons
> Learn how to create custom case and issue statuses and resolution reasons in Cortex.
Applies to: XSIAM AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/customize-cases-and-issues/create-custom-case-statuses-and-resolution-reasons, cortex-agentix/configure-cortex-agentix/cases-and-issues-configuration/customize-your-cases/create-custom-case-statuses-and-resolution-reasons

[only XSIAM]

### Before you begin

**Note:**
Before you create a custom status, review the built-in options. For more information, see [Resolution reasons for cases and issues](../../detect-investigate-and-respond-to-threats/investigation-and-response/analyze-and-resolve-cases/resolve-the-case/resolution-reasons-for-cases-and-issues~xsiam.md).

[/only]

[only AGENTIX]

**Note:**
Before you create a custom status, please review the built-in options. For more information, see [Resolution reasons for cases and issues](../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/analyze-and-resolve-cases/resolve-the-case.md).

[/only]

We recommend using the built-in statuses and resolution reasons where possible. Custom statuses and resolution reasons might not be supported by all content, and status syncing can take time.

In addition, custom statuses affect Cortex’s ability to learn, correctly identify, and score future cases.

[only XSIAM]

Create custom case statuses and resolution reasons that match your workflow. These settings apply to cases and issues. You can also use them in playbooks.

Creating custom case statuses and resolution reasons requires the **View/Edit** RBAC permission for **Case Properties** under **Configurations** → **Object Setup**.

[/only]

[only AGENTIX]

You can create custom cases statuses and custom resolution reasons that are tailored to your workflow. Custom case statuses and resolution reasons apply to case and issue statuses, and can also be used in playbooks.

Adding custom, case statuses, and resolution reasons requires a **View/Edit** RBAC permission for **Case Properties** (under **Configurations** → **Object Setup**).

[/only]

**Note:**
After creation, custom statuses and resolution reasons cannot be deleted or modified.

[only XSIAM]

### Create custom case statuses

[/only]

[only AGENTIX]

How to create custom case statuses

[/only]

1.  Go to **Configurations** → **Object Setup** → **Cases** → **Properties**.

    The existing statuses and resolution types are listed.
2. In the **Add another status** field, type a new status and click **Save**.
3. Click **Edit** to rearrange the order of the statuses. This order is presented when you set a status or select a resolution type.
