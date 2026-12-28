---
description: Add command and script tasks to a playbook.
tags:
  - cortex-cloud
  - cortex-cloud-runtime
---

# Add commands and scripts

Adding commands and scripts to playbooks enables automating repetitive tasks and executing custom actions to enhance efficiency and streamline workflow processes.

{% hint style="info" %}
If you want to add a script that is not yet adopted, Cortex Cloud automatically installs the content pack containing the script. If the script requires an integration instance, you are prompted to configure one.
{% endhint %}

1. From the **Task Library** pane, click **Commands & Scripts**.
2.  Search for a specific script, or click an integration from the list.

    If you click an integration, it expands to show all the scripts it includes.<br>

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>If you require a custom script, use the Agentic Assistant with the <strong>Automation Engineer</strong> agent to leverage the Cortex Agentic built-in LLM to quickly and efficiently generate functional Python scripts from natural language prompts. For more information, see <a href="../../../scripts/create-a-script">Create a script</a>.</p></div>
3.  Hover over the script you want and drag it onto the playbook editor. The Task Details pane opens.

    A green check mark next to the script indicates the script is adopted and the integration instance containing the script is configured.

    You are notified if any relevant integration instances require updates. Once installed, you are prompted to configure integration instance settings.
4.  If the content pack containing the script you want is not installed, it will automatically install. You then configure an integration instance, if required, by clicking **Create an instance now.**

    If the script belongs to multiple content packs, select from a drop down list which one to install.

    If you add the script and it requires an integration instance, Cortex Cloud indicates you need to set up an integration to run the script.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>If you do not have permission to download the script, contact your administrator for help. You can also filter by "show only configured" to show scripts you can use.</p></div>
5. In the integration instance settings pane, enter values for the settings fields.
6. Click **Save & Exit** for the integration instance.
7. Select the **Task Type** the script will be based on, either **Standard Task** or **Conditional Task**.
   * Standard task: Use a Standard task when you want to perform a manual or automated action as part of a workflow, for example, when an analyst needs to confirm information or escalate a case.
   * Conditional task: Use a Conditional task to validate conditions based on values or parameters and take appropriate direction in the playbook workflow.
8. Configure the script or command settings as follows.

<table><thead><tr><th width="121.203125">Tab</th><th>Details</th></tr></thead><tbody><tr><td>Inputs</td><td>Each script has its own set of input arguments (or none). You can set each argument to a specific value (by typing directly on the line under the argument name), or you can click the curly brackets to define a source field to populate the argument.</td></tr><tr><td>Outputs</td><td>Each script has its own set of output arguments (or none).</td></tr><tr><td>Mapping</td><td><p>Map the output from a playbook task directly to an issue field.</p><p>The value for an output key populates the specified field per issue. This is a good alternative to using a task with the <code>setIssue</code> command.</p><p>The output value is dynamic and is derived from the context at the time that the task is processed. As a result, parallel tasks that are based on the same output may return inconsistent results.</p><ol><li>In the <strong>Mapping</strong> tab, click <strong>Add custom output mapping</strong>.</li><li>Under <strong>Outputs</strong>, select the context output to map to an issue field. Click the curly brackets to see a list of the output parameters available from the script.</li><li>Under <strong>Field to fill,</strong> select the field that you want to populate with the output.</li><li>Click <strong>Save</strong>.</li></ol></td></tr><tr><td>Advanced</td><td><p>Includes the following fields.</p><ul><li><strong>Register as case timeline record</strong>: If enabled, the results of the task execution appear as a record in the case timeline. If enabled, you must enter a <strong>Record name.</strong> You have the option of adding an <strong>Effective time</strong>, <strong>Description</strong>, <strong>Tags</strong>, and marking the record as evidence and adding an evidence comment.<br>NOTE: Only enter an <strong>Effective time</strong> if you want the same exact time recorded every time the playbook task executes.</li><li><strong>Using</strong>: Choose which integration instance will execute the command, or leave empty to use all integration instances.</li><li><strong>Extend context</strong>: Append the extracted results of the action to the context. For example, "newContextKey1=path1::newContextKey2=path2" returns "[path1:'aaa',path2: 'bbb', newContexKey1: 'aaa',newContextKey2:'bbb']"</li><li><strong>Ignore outputs:</strong> If set to true, will not store outputs into the context (besides the extended outputs).</li><li><strong>Execution timeout (seconds):</strong> Sets the command execution timeout in seconds.</li><li><p><strong>Indicator Extraction mode:</strong> Choose when to extract indicators:</p><ul><li><strong>Use system default:</strong> This is the default setting.</li><li><strong>None:</strong> Do not perform indicator extraction</li><li><strong>Inline:</strong> Before other playbook tasks</li><li><strong>Out of band:</strong> While other tasks are running</li></ul></li><li><strong>Mark results as note</strong></li><li><strong>Run without a worker</strong></li><li><strong>Skip this branch if this script/playbook is unavailable</strong></li><li><strong>Quiet Mode</strong>: When in quiet mode, tasks do not display inputs and outputs or extract indicators. Errors and warnings are still documented. You can turn quiet mode on or off at the task or playbook level.</li></ul></td></tr><tr><td>Details</td><td><p>Includes the following fields.</p><ul><li><strong>Tag the result with</strong>: Add a tag to the task result. You can use the tag to filter entries in the War Room.</li><li><strong>Task description (Markdown supported)</strong>: Provide a description of what this task does. You can enter objects from the context data in the description. For example, in a communication task, you can use the recipient’s email address. The value for the object is based on what appears in the context every time the task runs.</li></ul></td></tr><tr><td>On Error</td><td><p>Includes the following fields.</p><ul><li><strong>Number of retries</strong>: How many times the task should retry running if there is an error. Default is 0.</li><li><p><strong>Retry interval (seconds)</strong>: How long to wait between retries. Default is 30 seconds.</p><p>The maximum retry interval is 800 seconds (13.3 minutes). If you enter a value greater than 800 seconds, the retry interval will be limited to 800 seconds.</p></li><li><p><strong>Error handling</strong>: How the task should behave if there is an error while running the script. Options are:</p><ul><li><strong>Stop</strong></li><li><strong>Continue</strong></li><li><p><strong>Continue on error path(s)</strong></p><p>This option configures the task to handle potential errors that may occur when executing the current task's script.</p></li></ul></li></ul></td></tr></tbody></table>

9. Click OK.
10. Connect the task you added by dragging and dropping a wire.
