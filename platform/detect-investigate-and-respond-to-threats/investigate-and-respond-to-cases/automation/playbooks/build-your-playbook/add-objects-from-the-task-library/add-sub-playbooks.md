# Add sub-playbooks
> Add sub-playbooks to reuse automation steps within a playbook.
Applies to: XDR CLOUD-RT AGENTIX
Other versions: CLOUD-PM `../../../../../../cases-and-issues/investigation-and-response/automation/playbooks/build-your-playbook/add-objects-from-the-task-library/add-sub-playbooks.md`; XSIAM `../../../../../../configure-cortex-xsiam/automations/playbooks/build-your-playbook/add-objects-from-the-task-library/add-sub-playbooks.md`
src: cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/build-your-playbook/add-objects-from-the-task-library/add-sub-playbooks, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/playbooks/build-your-playbook/add-objects-from-the-task-library/add-sub-playbooks, cortex-agentix/configure-cortex-agentix/automations/playbooks/build-your-playbook/add-objects-from-the-task-library/add-sub-playbooks

[only XDR]

Sub-playbooks are playbooks that are nested under other playbooks. They appear as tasks in the parent playbook flow and are indicated by the sub-playbook icon [icon: sub playbook icon 2]. A sub-playbook can also be a parent playbook in a different use case.

[/only]

[only CLOUD-RT]

Sub-playbooks are playbooks that are nested under other playbooks. They appear as tasks in the parent playbook flow and are indicated by the sub-playbook icon [[icon: sub playbook icon 2]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/2r2NUX58mizX8MPEqunKEg-5CAbsl8idaK8R43ZLhoTOw). A sub-playbook can also be a parent playbook in a different use case.

[/only]

[only XDR CLOUD-RT]

For example, [IP Enrichment - Generic v2](https://xsoar.pan.dev/docs/reference/playbooks/ip-enrichment---generic-v2) and [Retrieve File From Endpoint - Generic v3](https://xsoar.pan.dev/docs/reference/playbooks/retrieve-file-from-endpoint---generic-v3) playbooks are usually used as part of a bigger investigation.

[/only]

[only AGENTIX]

ub-playbooks are playbooks that are nested under other playbooks. They appear as tasks in the parent playbook flow and are indicated by the sub-playbook icon [icon: sub playbook icon 2]. A sub-playbook can also be a parent playbook in a different use case.

For example, the [IP Enrichment - Generic v2](https://xsoar.pan.dev/docs/reference/playbooks/ip-enrichment---generic-v2) playbook is usually used as part of a bigger investigation.

[/only]

Since sub-playbooks are building blocks that can be used in other playbooks and use cases, you should define generic inputs for them.

Inputs can be passed to sub-playbooks from the parent playbook, used and processed in the sub-playbook, and sent as output to the parent playbook.

**Note:**
To modify the settings or task configurations for system playbooks (out-of-the-box playbooks), your role must have the **Edit Public Playbooks** permission enabled. If this permission is not enabled, system playbooks will remain read-only. For more information, see [Manage access to playbooks and scripts](../../../../../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-access-to-objects/manage-access-to-playbooks-and-scripts.md).

1. From the **Task Library** pane, click **Playbooks**.
2.  Find the relevant sub-playbook by either searching for a specific playbook by name in your Org repository from the **Org Playbooks** tab, or by adopting a playbook from the **Playbooks catalog** tab.

    You can sort alphabetically **(ABC)** or by **Last Modified**.
3.  Hover over the playbook you want and drag it onto the playbook editor.

    When you adopt a playbook from the **Playbooks Catalog**, installation may take some time.

[only XDR AGENTIX]

    When you adopt a system playbook, it is locked and you can only make limited changes to the playbook settings from the Playbook Starts task. For full editing capabilities, click [icon: three dots] and select either **Duplicate** (create a copy of the playbook to edit) or **Edit Playbook** (detach the playbook). A detached playbook does not receive updates in future content releases. If you reattach the playbook, the latest content updates will be applied and any edits you made will be overridden.

    1. If after adopting a playbook you see a warning [icon: sub playbook icon warning] indicating the sub-playbook is not ready to use, click the playbook to open its **Task Details** pane.
    2. In the error message, click the **Open it** link to view the sub-playbook in a new tab in the playbook editor.
    3. Scroll through the sub-playbook. If there is a task that requires integration setup, click the task to open the **Task Details** pane and click the **Create an instance now** link.
    4. In the integration instance settings pane, enter values for the settings fields.
    5. Click **Save & Exit** for the integration instance.
4. Configure the sub-playbook.
   1. In your main playbook editor, click the sub-playbook you added. The **Task Details** pane opens.
   2. Click the **Open sub-playbook** link to open the sub-playbook in a new tab. You can then view and edit the tasks in the sub-playbook.
   3. Click the curly brackets next to the sub-playbook name to select the data source for the sub-playbook.
   4.  Configure the sub-playbook settings from the following tabs.

[/only]

[only CLOUD-RT]

    When you adopt a system playbook, it is locked and you can only make limited changes to the playbook settings from the Playbook Starts task. For full editing capabilities, click [[icon: three dots]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/dKzvVpNLR7AFb4tlDc4XzA-5CAbsl8idaK8R43ZLhoTOw) and select either **Duplicate** (create a copy of the playbook to edit) or **Edit Playbook** (detach the playbook). A detached playbook does not receive updates in future content releases. If you reattach the playbook, the latest content updates will be applied and any edits you made will be overridden.

    1. If after adopting a playbook you see a warning [[icon: sub playbook icon warning]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/zYuqVEyA5eUf~tjeeF3mMA-5CAbsl8idaK8R43ZLhoTOw) indicating the sub-playbook is not ready to use, click the playbook to open its **Task Details** pane.
    2. In the error message, click the **Open it** link to view the sub-playbook in a new tab in the playbook editor.
    3. Scroll through the sub-playbook. If there is a task that requires integration setup, click the task to open the **Task Details** pane and click the **Create an instance now** link.
    4. In the integration instance settings pane, enter values for the settings fields.
    5. Click **Save & Exit** for the integration instance.
4. Configure the sub-playbook.
   1. In your main playbook editor, click the sub-playbook you added. The **Task Details** pane opens.
   2. Click the **Open sub-playbook** link to open the sub-playbook in a new tab. You can then view and edit the tasks in the sub-playbook.
   3. Click the curly brackets next to the sub-playbook name to select the data source for the sub-playbook.
   4.  Configure the sub-playbook settings from the following tabs.

[/only]

| Tab | Settings |
|---|---|
| Inputs | Any required input arguments for the sub-playbook. |
| Outputs | Any outputs defined for the sub-playbook. |
| Advanced |

- **Register as case timeline record**: If enabled, the results of the sub-playbook execution appear as a record in the case timeline. If enabled, you must enter a **Record name.** You have the option of adding an **Effective time**, **Description**, **Tags**, and marking the record as evidence and adding an evidence comment.

### Note
Only enter an **Effective time** if you want the same exact time recorded every time the sub-playbook executes.

- **Skip this branch if this script/playbook is unavailable**

- **Quiet Mode**: Determines whether this task uses the playbook default setting for quiet mode. When in quiet mode, tasks do not display inputs and outputs or extract indicators. Errors and warnings are still documented. You can turn quiet mode on or off at the task or playbook level.

|
| Loop | Click one of the following options to define loop settings:

- **None**: (Default) The sub-playbook does not loop.

- **Built-in**: Use built-in functions to define loop settings.

- Exit when: Defines when to exit the loop. Click {} and expand the source category. Hover over the required source, then click **Filter &#x26; Transform** to manipulate the data.

- Equals (String): Select the operator that evaluates the values.

- Max iterations: Defines how many times the loop runs. Balance iterations and intervals to avoid overloading the server.

- Sleep: Defines the seconds between iterations. Balance iterations and wait time to avoid overloading the server.

- **For each input:** Runs the sub-playbook based on defined inputs. Enter the number of seconds to wait between iterations.

- **Choose Loop automation:** Select the automation from the drop-down list to define when to exit the loop. The parameters that appear are applicable to the selected automation.

For more information, see [Configure a sub-playbook loop](../../../../../../configure-cortex-xsiam/automations/playbooks/build-your-playbook/customize-your-playbook/configure-a-sub-playbook-loop.md).
|
| Details | **Task description (Markdown supported)**: Displays a description for this playbook (if one exists). |
5. Select whether the outputs of the sub-playbook are **Shared globally** or **Private to sub-playbook** (default).
6. Click **OK**.
7. Connect the sub-playbook you've added by dragging and dropping a wire.
