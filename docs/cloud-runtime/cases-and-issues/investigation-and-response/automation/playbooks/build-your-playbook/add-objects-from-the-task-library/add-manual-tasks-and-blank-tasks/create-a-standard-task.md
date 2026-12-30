# Create a standard task

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Automation > Playbooks > Build your playbook > Add objects from the Task Library > Add manual tasks and blank tasks > Create a standard task
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/playbooks/build-your-playbook/add-objects-from-the-task-library/add-manual-tasks-and-blank-tasks/create-a-standard-task
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/playbooks/build-your-playbook/add-objects-from-the-task-library/add-manual-tasks-and-blank-tasks/create-a-standard-task
Applies to: Cortex Cloud
Products: cortex-cloud, cortex-cloud-runtime
Summary: Define a Standard task in Cortex Cloud.

Standard tasks can require manual verification before automated actions continue. They can also automate actions, such as parsing files or enriching indicators.

Step 1

From the **Task Library** pane, select a task.

For example, select **Blank Task**.

Step 2

In the **Task Details** pane, select the **Standard** task type.

Step 3

Enter a meaningful value in **Task Name**.

Use a name that describes the data you collect.

Step 4

Configure the required Standard task options.\
Standard tasks include the following fields and tabs:

- Choose script field: **Inputs**: Each script has its own set of input arguments (or none). You can set each argument to a specific value (by typing directly on the line under the argument name) or you can click the curly brackets to define a source field to populate the argument.
- Choose script field: **Outputs**: Each script has its own set of output arguments (or none).
- Choose script field: **Mapping**: Map the output from a playbook task directly to an issue field. The value for an output key populates the specified field per issue. This is a good alternative to using a task with the `setIssue` command. &gt; **Warning:** &gt; The output value is dynamic and is derived from the context at the time that the task is processed. As a result, parallel tasks that are based on the same output may return inconsistent results. 1. In the **Mapping** tab, click **Add custom output mapping**. 2. Under **Outputs**, select the output parameter whose output you want to map. Click the curly brackets to see a list of the output parameters available from the script. 3. Under **Field to fill**, select the field that you want to populate with the output. 4. Click **Save**.
- Choose script field: In the **Mapping** tab, click **Add custom output mapping**.
- Choose script field: Under **Outputs**, select the output parameter whose output you want to map. Click the curly brackets to see a list of the output parameters available from the script.
- Choose script field: Under **Field to fill**, select the field that you want to populate with the output.
- Choose script field: Click **Save**.
- Choose script field: **Advanced**: Includes the following fields. - **Using**: Choose which integration instance will execute the command, or leave empty to use all integration instances. - **Extend context:** Append the extracted results of the action to the context. For example, "newContextKey1=path1::newContextKey2=path2" returns "[path1:'aaa',path2: 'bbb', newContexKey1: 'aaa',newContextKey2:'bbb']" - **Ignore outputs:** If set to true, will not store outputs into the context (besides the extended outputs). - **Execution timeout (seconds)**: Sets the command execution timeout in seconds. - **Indicator Extraction mode:** Choose when to extract indicators: - **None**: Do not perform indicator extraction - **Inline**: Before other playbook tasks - **Out of band:** While other tasks are running - **Mark results as note** - **Mark results as evidence** - **Run without a worker** - **Skip this branch if this script/playbook is unavailable** - **Quiet Mode:** When in quiet mode, tasks do not display inputs and outputs or extract indicators. Errors and warnings are still documented. You can turn quiet mode on or off at the task or playbook level.
- Choose script field: **Using**: Choose which integration instance will execute the command, or leave empty to use all integration instances.
- Choose script field: **Extend context:** Append the extracted results of the action to the context. For example, "newContextKey1=path1::newContextKey2=path2" returns "[path1:'aaa',path2: 'bbb', newContexKey1: 'aaa',newContextKey2:'bbb']"
- Choose script field: **Ignore outputs:** If set to true, will not store outputs into the context (besides the extended outputs).
- Choose script field: **Execution timeout (seconds)**: Sets the command execution timeout in seconds.
- Choose script field: **Indicator Extraction mode:** Choose when to extract indicators: - **None**: Do not perform indicator extraction - **Inline**: Before other playbook tasks - **Out of band:** While other tasks are running
- Choose script field: **None**: Do not perform indicator extraction
- Choose script field: **Inline**: Before other playbook tasks
- Choose script field: **Out of band:** While other tasks are running
- Choose script field: **Mark results as note**
- Choose script field: **Mark results as evidence**
- Choose script field: **Run without a worker**
- Choose script field: **Skip this branch if this script/playbook is unavailable**
- Choose script field: **Quiet Mode:** When in quiet mode, tasks do not display inputs and outputs or extract indicators. Errors and warnings are still documented. You can turn quiet mode on or off at the task or playbook level.
- Choose script field: **Details**: Includes the following fields. - **Tag the result with**: Add a tag to the task result. You can use the tag to filter entries in the War Room. - **Task description (Markdown supported):** Describe what this task does. You can enter objects from the context data in the description. For example, in a communication task, you can use the recipient’s email address. The value for the object is based on what appears in the context every time the task runs.
- Choose script field: **Tag the result with**: Add a tag to the task result. You can use the tag to filter entries in the War Room.
- Choose script field: **Task description (Markdown supported):** Describe what this task does. You can enter objects from the context data in the description. For example, in a communication task, you can use the recipient’s email address. The value for the object is based on what appears in the context every time the task runs.
- Choose script field: **On Error:** Includes the following fields. - **Number of retries**: How many times the task should retry running if there is an error. Default is 0. - **Retry interval (seconds):** How long to wait between retries. Default is 30 seconds. The maximum retry interval is 800 seconds (13.3 minutes). If you enter a value greater than 800 seconds, the retry interval will be limited to 800 seconds. - **Error handling:** How the task should behave if there is an error. Options are: - **Stop** - **Continue** - **Continue on error path(s)** This option configures the task to handle potential errors that may occur when executing the current task's script.
- Choose script field: **Number of retries**: How many times the task should retry running if there is an error. Default is 0.
- Choose script field: **Retry interval (seconds):** How long to wait between retries. Default is 30 seconds. The maximum retry interval is 800 seconds (13.3 minutes). If you enter a value greater than 800 seconds, the retry interval will be limited to 800 seconds.
- Choose script field: **Error handling:** How the task should behave if there is an error. Options are: - **Stop** - **Continue** - **Continue on error path(s)** This option configures the task to handle potential errors that may occur when executing the current task's script.
- Choose script field: **Stop**
- Choose script field: **Continue**
- Choose script field: **Continue on error path(s)** This option configures the task to handle potential errors that may occur when executing the current task's script.
- Manual task settings tab: **Default assignee:** Assign an owner to this task.
- Manual task settings tab: **Only the assignee can complete the task**: Stop the playbook from proceeding until the task assignee completes the task. By default, in addition to the task assignee, the default administrator can also complete the blocked task. You can also block tasks until a user with an external email address completes the task.
- Manual task settings tab: **Task SLA:** Set the SLA in granularity of weeks, days, hours, and minutes.
- Manual task settings tab: **Set task Reminder at:** Set a reminder for the task in the granularity of weeks, days, hours, and minutes.
- Advanced tab: **Register as case timeline record**: If enabled, the results of the task execution appear as a record in the case timeline. If enabled, you must enter a **Record name.** You have the option of adding an **Effective time**, **Description**, **Tags**, and marking the record as evidence and adding an evidence comment. NOTE: Only enter an **Effective time** if you want the same exact time recorded every time the playbook task executes.
- Advanced tab: **Quiet Mode:** Determines whether this task uses the playbook default setting for quiet mode. When in quiet mode, tasks do not display inputs and outputs or extract indicators. Errors and warnings are still documented. You can turn quiet mode on or off at the task or playbook level.
- Details tab: **Tag the result with:** Add a tag to the task result. You can use the tag to filter entries in the War Room.
- Details tab: **Task description (Markdown supported):** Provide a description of what this task does. You can enter objects from the context data in the description. For example, in a communication task, you can use the recipient’s email address. The value for the object is based on what appears in the context every time the task runs.

5.  Click **Save**.

    The task is added in the playbook editor.

    If you selected a system script in the settings, the task logo indicates **Built-in**.
6. Connect the tasks you've added in their logical order by dragging and dropping a wire from one task to another.
7. Save the playbook.
