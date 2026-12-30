# Use the Work Plan in an investigation

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Investigate issues > Use the Work Plan in an investigation
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/investigate-issues/use-the-work-plan-in-an-investigation
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cases-and-issues/investigation-and-response/investigate-issues/use-the-work-plan-in-an-investigation
Applies to: Cortex Cloud
Products: cortex-cloud-runtime, cortex-cloud
Summary: Use a Work Plan to organize investigation tasks and progress.

The Work Plan is a visual representation of the running playbook assigned to the issue. Playbooks enable you to automate many security processes, such as managing your investigations and handling tickets. Work Plans enable you to monitor and manage a playbook workflow, and add new tasks to tailor the playbook to a specific investigation.

In an investigation, when you open the **Work Plan** tab you can see the playbook, the playbook name, and navigation tools.

By default, the **Follow** checkbox is checked, which allows you to see the playbook executing in real-time. The playbook moves when a task is completed.

### Work Plan actions

| Action | Description |
| --- | --- |
| Change the default playbook | On the left-hand side of the window, select the playbook you want to run. When changing the playbook, all completed tasks are removed and the new playbook will run. |
| Rerun the playbook | When changing the playbook, select the current playbook to run again. |
| View inputs and outputs | View the inputs and outputs of each task that has run. You can't view inputs and outputs of any task that hasn't run. |
| Manage tasks | View, create, and edit a playbook task. Designate tasks as complete, assign an owner, set a due date, and add comments and completed notes. You can manage these tasks in the CLI by using the `/task` command. |
| Export to a PNG | Export the Work plan to a PNG format for easy analysis. |

The color coding and symbols in the Work Plan help you to easily troubleshoot errors or respond to manual steps.

> **Note:** ### Important
>
> **Note:** A playbook will not continue its execution path if a prior task has failed; you must resolve the failed task before subsequent tasks can run.

**Playbook task icons in the playbook editor**

****
- Description: **Standard manual task**
An arrow with a light blue square background indicates a standard manual task. The following are kinds of standard tasks.
- Manual Standard task (no lightning bolt script logo): These tasks are used where usually it's not possible to automate them. You can add comments, assign them to an owner, and set a due date. The analyst who is responsible for the investigation needs to complete the task before the playbook can continue running. A user icon ( ) indicates the task requires manual inputs.
- Automated Standard task (with lightning bolt script logo): A single command or script that is set to automatically run when the playbook execution reaches this step. Some scripts need arguments in order to run - make sure to set them up properly. If left empty, the analyst who is responsible for the investigation will need to complete them so the script will run and the playbook can continue its execution.
- Automated Standard task (with Builtin logo): A single system command or script that is set to automatically run when the playbook execution reaches this step. Some scripts need arguments in order to run - make sure to set them up properly. If left empty, the analyst who is responsible for the investigation will need to complete them so the script will run and the playbook can continue its execution.
- Automated Standard task (with Multi Command logo): A generic single command or script that can be used with multiple integrations is set to automatically run when the playbook reaches this step. Some scripts need arguments in order to run - make sure to set them up properly. If left empty, the analyst who is responsible for the investigation will need to complete them so the script will run and the playbook can continue its execution.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|                                  | **Conditional task**
A diamond icon in a purple square background indicates a conditional task used as a decision tree in your playbook. The following are kinds of conditional tasks.
- Manual conditional task. A user icon ( [image: user_icon.png]) indicates the task requires manual input.
- Automated conditional task (with the lightning bolt script logo).
- Automated conditional task that uses a system script (with the Builtin logo).

|
| [image: data_collection_task.png] | **Data collection task / Communication task**
The speech bubble in a turquoise background indicates a data collection task. This task prompts the receivers to respond to a multi-question form and submit replies, even if they are not Cortex users. A user icon ( ) indicates the task requires manual input.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| [image: sub-playbook_task.png]        | **Sub-playbook task**
The workflow icon in a blue background indicates that the task is a playbook nested within the parent playbook. You can view the playbook by opening the task and selecting Open sub-playbook.
The red warning icon indicates the sub-playbook is not ready to use. Open it to review the errors.

|
|                                  | **Task containing an error**
Scripts or sub-playbooks that have errors are designated by a red triangle. You need to open the script or sub-playbook to review the errors.

|
|                                  | **Task containing a deprecated script or needs to be updated**
Scripts or sub-playbooks that have updates or are deprecated are designated by a yellow triangle. You need to update the scripts, integration commands, or sub-playbook tasks to their most current version.

|
| [image: skip.png]                                   | **Set to skip**
For the debugger, when a task is set to skip, the skip icon will be orange.

|
| [image: breakpoint.png]                       | **Breakpoint**
For the debugger, when the playbook reaches a breakpoint, the task has an orange line at the top to indicate the breakpoint.

|
| [image: overriden.png]                         | **Overridden inputs or outputs**
For the debugger, when a task is set to have overridden inputs or outputs, the word Input or Output appears in orange.

|
|                                  | **Pending/in queue task**
When the playbook starts to run, all tasks that are about to be performed are grayed out.

|
|                                  | **Running/ in progress task**
A spinning circle inside the gray square indicates a running/in progress task.

|
|                                  | **Completed task**
The green square indicates a completed task.

|
|                                  | **Waiting task**
The orange square indicates that the task is pending action.
If you hover over the icon in the top left corner, details about the reason the task is in waiting mode appear.
The user icon ( ) indicates the task requires you to open it and manually mark it as complete.
A speech bubble icon () indicates the task is waiting for a questionnaire to be completed.
 |
|                                  | **Failed task**
The red warning icon indicates that the automation failed to complete as expected and requires manual inspection and troubleshooting. Contact your Cortex Cloud administrator.
If you hover on the icon in the top left corner, details about the specific problem appear.
If a red warning icon is paired with the clock icon (), the task’s SLA is overdue.

|
| [image: skipped.png]                             | **Skipped task**
The task will look faded to indicate it was not executed. This can happen if this task was set to be skipped when an error occurs, or if it is in a branch that was not executed if a condition wasn’t met.

|

**Add ad-hoc tasks to the Work Plan**

As part of your issue investigation, within the Work Plan you can create tasks for a specific iteration of a playbook. The task type can be an automation or another playbook. For example, within a manual task, you might need to enrich some data and run an investigation playbook.

When you create a task, add a name, automation, and description. The name and description should be meaningful so that the task corresponds to the data that you are collecting.

1. In the **Cases** page, select the case to update.
2. In the **Issues &amp; Insights** tab, click the issue to add the task to and then click the **Work Plan** tab.
3. In the Work Plan, go to the task where you want to add a new task and click the + sign at the bottom right-hand corner of the task.
4. Select the task type:
   * **Standard**: Runs a single automation.
   * **Playbook**: Runs a playbook to enhance the investigation.
5. Click **Save**.
6. To run the Work Plan again click the **Run Again** icon.
