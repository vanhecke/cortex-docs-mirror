# Configure playbook settings
> Configure Cortex playbook names, permissions, inputs, and output settings.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/automations/playbooks/build-your-playbook/configure-playbook-settings, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/build-your-playbook/configure-playbook-settings, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/playbooks/build-your-playbook/configure-playbook-settings, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/playbooks/build-your-playbook/configure-playbook-settings, cortex-agentix/configure-cortex-agentix/automations/playbooks/build-your-playbook/configure-playbook-settings

After selecting the playbook you want to edit or after creating a new playbook, configure playbook settings as relevant, including:

[only XSIAM XDR CLOUD-PM CLOUD-RT]

* Triggers: Define the condition applied to a specific issue that will trigger the playbook to run. Leave these settings empty to use the playbook as a sub-playbook or to only run the playbook manually. For more information, see [Create an automation rule](../../create-an-automation-rule.md).
* Inputs and outputs: Define and fill in input and output parameters required for the playbook to function correctly, grouping them as needed.
* Playbook input and output grouping: Playbook input and output fields are collected into groups. This organizes the inputs and outputs, providing clarity and context to understand which inputs are relevant to which playbook flow.

### Playbook group permissions

\
Users with permission to edit playbooks can add, edit, and delete groups and input and output fields. Users without this permission can only view groups, inputs, and outputs.

Work with playbook input and output groups

\
You can do the following with groups:

[/only]

[only XSIAM]

* Add or delete a group. Deleting a group deletes all the fields defined in the group.
* Change the name and/or description of the group.
* Change the order in which groups appear by dragging.
* Collapse and expand a group.

### Manage input or output fields within a group

[/only]

[only XDR CLOUD-PM CLOUD-RT]

    * Add or delete a group. Deleting a group deletes all the fields defined in the group.
    * Change the name and/or description of the group.
    * Change the order groups appear by dragging.
    * Collapse and expand a group.

    \
    **Manage input or output fields within a group**

[/only]

[only XSIAM XDR CLOUD-PM CLOUD-RT]

\
You can do the following with input or output fields within a group:

* Add, edit, or delete fields within a group. Input or output fields are always part of a group.
* Move fields between groups by dragging.
* Change field order within a group by dragging.
* General settings: Define roles for edit access and whether to run the playbook in Quiet Mode. In Quiet Mode, playbook tasks do not save inputs and outputs or extract indicators. Tasks are not indexed, so you cannot search for the results of specific tasks. All the information is still available in the context data, and errors and warnings are written to the War Room.

[/only]

[only XSIAM]

### **How to configure playbook settings in Cortex XSIAM**

**Warning:**
**Modifying system playbooks**: To change settings or tasks for system playbooks, you must have the **Edit Public Playbooks** permission, as these objects are public and read-only by default. If certain options are unavailable, contact your administrator. For more information, see [Manage access to playbooks and scripts](../../../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management.md).

[/only]

[only AGENTIX]

* Triggers: Define the condition applied to a specific issue that will trigger the playbook to run. Leave these settings empty to use the playbook as a sub-playbook or to only run the playbook manually. For more information, see [Create an automation rule](../../create-an-automation-rule.md).
* Inputs and outputs: Define and fill in input and output parameters required for the playbook to function correctly, grouping them as needed.
* Playbook input and output grouping:\
  General settings: Define roles for edit access and whether to run the playbook in Quiet Mode. In Quiet Mode, playbook tasks do not save inputs and outputs or extract indicators. Tasks are not indexed, so you cannot search for the results of specific tasks. All the information is still available in the context data, and errors and warnings are written to the War Room.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

**How to configure playbook settings**

[/only]

[only XDR CLOUD-PM CLOUD-RT]

**Note:**
**Modifying system playbooks**: To change settings or tasks for system playbooks, you must have the **Edit Public Playbooks** permission, as these objects are public and read-only by default. If certain options are unavailable, contact your administrator. For more information, see [Manage access to playbooks and scripts](../../../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-access-to-objects/manage-access-to-playbooks-and-scripts.md).

[/only]

[only AGENTIX]

**Note:**
### Keep in mind the following

**Modifying system playbooks**: To change settings or tasks for system playbooks, you must have the **Edit Public Playbooks** permission, as these objects are public and read-only by default. If certain options are unavailable, contact your administrator. For more information, see [Manage access to playbooks and scripts](../../../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-access-to-objects/manage-access-to-playbooks-and-scripts.md).

[/only]

1.  In the playbook editor, click the settings wheel on the **Playbook Starts** task.

    The **Playbook Settings** pane opens, showing the playbook name, description and tags at the top. You can edit these fields by clicking the pencil icon.

    The pane opens with the **Triggers** tab at the bottom.

    If the playbook has inputs and outputs, the **Playbook Starts** task will show back and forth arrows. Clicking them opens the **Playbook Settings** pane **Inputs/Outputs** tab.

    The playbook is enabled by default. If the playbook is disabled, it will not run on an issue.
2.  In the **Triggers** tab, under **Automation Rules**, define the rule that will trigger the playbook.

    1. Click **Add a rule**.
    2. Set the name and description for the rule. The **Status** is by default enabled.
    3.  Define the condition and select the issue to apply the condition to that will trigger the playbook.

        To add rule conditions, in the **Issues** table use the filter to select a field and its value or right-click on a table cell to select that field and value.

[only XSIAM AGENTIX]

        For example, to define a trigger condition for Malware issues with severity Critical, find a Malware issue with Critical severity in the **Issues** table, right click the cell in the **Name** column and select **Show rows with 'Malware'**, and right click the cell in the **Severity** column and select **Show rows with 'Critical'**. This sets the filter for this condition.\
        For more information on Automation Rules, see [Create an automation rule](../../create-an-automation-rule.md).
    4. Click **Create**.

[/only]

[only XDR CLOUD-RT]

        \
        For example, to define a trigger condition for Malware issues with severity Critical, find a Malware issue with Critical severity in the **Issues** table, right click the cell in the **Name** column and select **Show rows with 'Malware'**, and right click the cell in the **Severity** column and select **Show rows with 'Critical'**. This sets the filter for this condition.\
        \
        For more information on Automation Rules, see [Create an automation rule](../../create-an-automation-rule.md).
    4. Click **Create**.

[/only]

[only CLOUD-PM]

        For example, to define a trigger condition for Malware issues with severity Critical, find a Malware issue with Critical severity in the **Issues** table, right click the cell in the **Name** column and select **Show rows with 'Malware'**, and right click the cell in the **Severity** column and select **Show rows with 'Critical'**. This sets the filter for this condition.

        For more information on Automation Rules, see [Create an automation rule](../../create-an-automation-rule.md).
    4. Click **Create**.

[/only]

    This rule will trigger the playbook to run if no other Automation Rule triggers the playbook first. You can view and edit the order the rules run in the **Automation Rules** page.

    **Playbooks** lists any playbooks that use this playbook as a sub-playbook.
3.  In the **Inputs/Outputs** tab, add groups with input and output fields.

[only XSIAM]

    If a playbook input is designed to accept a credential object, users with the **Credentials** permission set to **None** will be unable to select pre-saved secrets from the configuration dropdowns. For more information, see [Credentials permissions](../../../../reference-and-developer-docs/role-based-access-control/configuration-permissions/credentials-permissions.md).

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

### Note
If a playbook input is designed to accept a credential object, users with the **Credentials** permission set to **None** will be unable to select pre-saved secrets from the configuration dropdowns.

[/only]

**Add a group**

1. Click **Add Input Group** or **Add Output Group**.
2. Enter a group name and description and click the check mark.
3. Add fields to the group.

**Note:**
If you do not add any fields, the group will be deleted when you click **Save**.

**Add an input field in a group**

1. Within a group, click **+ Add Input** at the bottom of the list of input fields. You may need to scroll down to see it.
2. Enter the input field **Name** (required), **Value**, and **Description**.
3. When you are done adding fields, click **Save**.

**Add an output field in a group**

1. Within a group, click **+ Add Output** or **+ Add Manually** at the bottom of the list of output fields. You may need to scroll down to see these options.
   * If you click **+ Add Output**, select from the outputs from previous tasks.
   * If you click **+ Add Manually**, enter the context path and description for the output.
2. When you are done adding fields, click **Save**.

4. In the **General** tab, configure the following:

[only XSIAM AGENTIX]

* Add roles for edit access to the playbook.
*   Optionally select **Quiet Mode** for playbooks with a heavy data load that might adversely affect performance, for example, a playbook that processes indicators from threat intel feeds.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

* Add roles for edit access to the playbook.
*   Optionally select Quiet Mode for playbooks with a heavy data load that might adversely affect performance.

[/only]

    In Quiet Mode, playbook tasks do not save inputs and outputs or extract indicators. Tasks are not indexed, so you cannot search on the results of the specific tasks. All the information is still available in the context data, and errors and warnings are written to the War Room.

    In the War Room (under the Case War Room tab for cases, and the War Room tab for issues), you can run the **!getInvPlaybookMetadata** command to analyze the size of playbook tasks in a specific issue Work Plan to determine whether to implement Quiet Mode for playbooks or tasks.
