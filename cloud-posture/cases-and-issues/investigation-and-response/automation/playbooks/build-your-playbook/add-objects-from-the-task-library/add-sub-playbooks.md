---
description: Add sub-playbooks to reuse workflows.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Add sub-playbooks

Sub-playbooks are playbooks that are nested under other playbooks. They appear as tasks in the parent playbook flow and are indicated by the sub-playbook icon [![sub-playbook-icon-2.png](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACcAAAAnCAYAAACMo1E1AAAACXBIWXMAABJ0AAASdAHeZh94AAAAB3RJTUUH6QMfCzMatxmuWAAAAVRJREFUWIXtlrFKw1AUhr+KpEpFSE1R6BCFSoWCips4d9DFTXEQcRQcfARfwGdwUBAHB4sgBXERXAsu6uIqOBRjh1prjUOGcAmE9iTBIPfbcvhz8t17uJdkqruuS0oZ+muBMLScFC0nRctJ0XJStJyU4SgvH+7DWE6tvb7B0XGUrj6R5JYqMJJVa5MTUTqqpHqsWk5KJLneT7DW/Y7SUSUTx5/w3ha8t+DsKg4ln4FPa24USrZas/LeqV2YU+tPL9D5kssNvHMHOzBfhqYTnivk4eYeTi7lcqKdO7+G+l14bnMNLFOq5dG33JQF1RWYLoJhQMGE01owlzVgYxUqs95CttehdgtOK0G5ku19CMAuwvIiXNSh3VFz5rifAyjPQONRJvd/77mk6XusTQcenv1n14VuL5hrf6o5gA/BSCGmSzgpUj1WLSdFy0nRclK0nBQtJ+UXE5dDtjamJVQAAAAASUVORK5CYII=)](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/2r2NUX58mizX8MPEqunKEg-5CAbsl8idaK8R43ZLhoTOw). A sub-playbook can also be a parent playbook in a different use case.

For example, [IP Enrichment - Generic v2](https://xsoar.pan.dev/docs/reference/playbooks/ip-enrichment---generic-v2) and [Retrieve File From Endpoint - Generic v3](https://xsoar.pan.dev/docs/reference/playbooks/retrieve-file-from-endpoint---generic-v3) playbooks are usually used as part of a bigger investigation.

Since sub-playbooks are building blocks that can be used in other playbooks and use cases, you should define generic inputs for them.

Inputs can be passed to sub-playbooks from the parent playbook, used and processed in the sub-playbook, and sent as output to the parent playbook.

{% hint style="info" %}
To modify the settings or task configurations for system playbooks (out-of-the-box playbooks), your role must have the **Edit Public Playbooks** permission enabled. If this permission is not enabled, system playbooks will remain read-only. For more information, see Manage access to playbooks and scripts.
{% endhint %}

1. From the [**Task Library**]() pane, click **Playbooks**.
2.  Find the relevant sub-playbook by either searching for a specific playbook by name in your Org repository from the **Org Playbooks** tab, or by adopting a playbook from the **Playbooks catalog** tab.

    You can sort alphabetically **(ABC)** or by **Last Modified**.
3.  Hover over the playbook you want and drag it onto the playbook editor.

    When you adopt a playbook from the **Playbooks Catalog**, installation may take some time.

    When you adopt a system playbook, it is locked and you can only make limited changes to the playbook settings from the Playbook Starts task. For full editing capabilities, click [![three-dots.png](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABoAAAAeCAYAAAAy2w7YAAAACXBIWXMAABJ0AAASdAHeZh94AAAAB3RJTUUH6QMfDSo09EJ2PQAAAIBJREFUSIntlCEOwCAMRf8WNMfpNXrWmt4IhwFNYI5NTKxmWUaf+qLJS5ufbmOMgRfY35C4yEUuOhEREBGICCJiEgXLcCkFvfeZLZg2CiHc5idsa/86L8OVxcugqmBmMDNU1SQyHTrnjJTSzBa+WYbWGmqtAIAYo0m2eOtc9G/RAX7QRNu0LuROAAAAAElFTkSuQmCC)](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/dKzvVpNLR7AFb4tlDc4XzA-5CAbsl8idaK8R43ZLhoTOw) and select either **Duplicate** (create a copy of the playbook to edit) or **Edit Playbook** (detach the playbook). A detached playbook does not receive updates in future content releases. If you reattach the playbook, the latest content updates will be applied and any edits you made will be overridden.

    1. If after adopting a playbook you see a warning [![sub-playbook-icon-warning.png](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADoAAAAzCAYAAADGtBvgAAAACXBIWXMAABJ0AAASdAHeZh94AAAAB3RJTUUH6QMfDDEf8Aou0AAAA1pJREFUaIHtml1IFFEUx39bthVq5mei0Boplkma9JJBICloEFqEUWEQ0UMfRA9BHy8VPkr4IPTmChWUDxJJKUaE5MdbJFFUKyTC0ppUtCpaVnt7mJWdaWa31e5V9+P3MnvOnMs9/7ln7507MzYhhCAGWLHUCSwWCcFOuMeg/wWMfV7MdEKzKgEKN0Fl+fzb2qxK9/5jcHbISE0Njhy4eFITHS6m0u1+vrxFAox+hMZbMP09/DYmoe1dMlNSx/gXePAk/HiDUPcYfByXnZI6ht6FH2sQOvNDdipqmZ4JPzZmlpe40GgjLjTaiAuNNuJCo42g2zQZXD8HSYlGn2ccbrap7NUapULLtsGa1UbfhnSVPQYnZko3LjTaUCr0t8/s+/lLZY/BUToZHTirHU8fgW+TcO+Ryt5CI11o4lrIdxh9GWna7Fuyxeh/9wF+zMrOwBrpQk/Vw/ZC+Oo1+lOSoKE2YGemwdNBuPNQdgbWKBnR9m7o6Qsdd3gfZKTK7j040oRmZ0DVbsjLBbsdMlPhbqc5brUd6mtgW4F2URpqofMZeCdlZWKNNKH5jkBpOnJhVyl09JgfuKWuM5Zw4SZ4+Va90Pg6Gm1IK92vXnj1PmALAT9/m+NmvhvjACYUly389ZJpeBTO3lDfqQwy06C+Gmorw4tXemekivT10HwFsuax5Yu4/6jNBo0X5icSIlBozR7I3+g3JiYQly+Dy/XPdhElNHEtnDgYsEVrK2JoCF9zszb7hSCihDbUQUqy33C5ED092u+REURX6Be7ESM0Jwvq9voNIbRR1CHa2mBqKmj7iBF6/jis8GcrurthZATsdmyXLkFODkxNIZzOoO0jQmj5Digr8ht6QQ4HtooKbCUlgO4CWLDshSashDNHA7ZwOgMl+vfRoqTnMAhNSZKe539zqFq3Zg4PGycdjwdx9SqiT7f51U9SOgxCs9Jh62YV6S6MlGQ4tt9vCIGvpcUYYLdDVZX2H9VhGHU/ptLV7xWXmt1l2kYd0EbJ6sbA5zOvoV4v4vZtg8skdGcxXDsH2ZnS8l0wO4p0Rn+/OWB2FtHUBB6P6ZQYGDDYlp/IzfHiNXz6suA8/5uCPCiYe6LodiN6e8NuaystheLigB3/jDXKiB2hbwaXOoXF4Q+zd/VUlZcBewAAAABJRU5ErkJggg==)](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/zYuqVEyA5eUf~tjeeF3mMA-5CAbsl8idaK8R43ZLhoTOw) indicating the sub-playbook is not ready to use, click the playbook to open its **Task Details** pane.
    2. In the error message, click the **Open it** link to view the sub-playbook in a new tab in the playbook editor.
    3. Scroll through the sub-playbook. If there is a task that requires integration setup, click the task to open the **Task Details** pane and click the **Create an instance now** link.
    4. In the integration instance settings pane, enter values for the settings fields.
    5. Click **Save & Exit** for the integration instance.
4. Configure the sub-playbook.
   1. In your main playbook editor, click the sub-playbook you added. The **Task Details** pane opens.
   2. Click the **Open sub-playbook** link to open the sub-playbook in a new tab. You can then view and edit the tasks in the sub-playbook.
   3. Click the curly brackets next to the sub-playbook name to select the data source for the sub-playbook.
   4.  Configure the sub-playbook settings from the following tabs.

       <table><thead><tr><th width="140">Tab</th><th>Settings</th></tr></thead><tbody><tr><td>Inputs</td><td>Any required input arguments for the sub-playbook.</td></tr><tr><td>Outputs</td><td>Any outputs defined for the sub-playbook.</td></tr><tr><td>Advanced</td><td><ul><li><strong>Register as case timeline record</strong>: If enabled, the results of the sub-playbook execution appear as a record in the case timeline. If enabled, you must enter a <strong>Record name.</strong> You have the option of adding an <strong>Effective time</strong>, <strong>Description</strong>, <strong>Tags</strong>, and marking the record as evidence and adding an evidence comment.</li></ul><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>Only enter an <strong>Effective time</strong> if you want the same exact time recorded every time the sub-playbook executes.</p></div><ul><li><strong>Skip this branch if this script/playbook is unavailable</strong></li><li><strong>Quiet Mode</strong>: Determines whether this task uses the playbook default setting for quiet mode. When in quiet mode, tasks do not display inputs and outputs or extract indicators. Errors and warnings are still documented. You can turn quiet mode on or off at the task or playbook level.</li></ul></td></tr><tr><td>Loop</td><td><p>Click one of the following options to define loop settings:</p><ul><li><strong>None</strong>: (Default) The sub-playbook does not loop.</li><li><p><strong>Built-in</strong>: Use built-in functions to define loop settings.</p><ul><li>Exit when: Defines when to exit the loop. Click {} and expand the source category. Hover over the required source, then click <strong>Filter &#x26; Transform</strong> to manipulate the data.</li><li>Equals (String): Select the operator that evaluates the values.</li><li>Max iterations: Defines how many times the loop runs. Balance iterations and intervals to avoid overloading the server.</li><li>Sleep: Defines the seconds between iterations. Balance iterations and wait time to avoid overloading the server.</li></ul></li><li><strong>For each input:</strong> Runs the sub-playbook based on defined inputs. Enter the number of seconds to wait between iterations.</li><li><strong>Choose Loop automation:</strong> Select the automation from the drop-down list to define when to exit the loop. The parameters that appear are applicable to the selected automation.</li></ul><p>For more information, see <a href="../customize-your-playbook/configure-a-sub-playbook-loop">Configure a sub-playbook loop</a>.</p></td></tr><tr><td>Details</td><td><strong>Task description (Markdown supported)</strong>: Displays a description for this playbook (if one exists).</td></tr></tbody></table>
5. Select whether the outputs of the sub-playbook are **Shared globally** or **Private to sub-playbook** (default).
6. Click **OK**.
7. Connect the sub-playbook you've added by dragging and dropping a wire.
