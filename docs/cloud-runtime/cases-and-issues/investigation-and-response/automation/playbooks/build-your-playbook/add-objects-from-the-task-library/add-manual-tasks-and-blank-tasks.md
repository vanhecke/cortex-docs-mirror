# Add manual tasks and blank tasks

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Automation > Playbooks > Build your playbook > Add objects from the Task Library > Add manual tasks and blank tasks
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/playbooks/build-your-playbook/add-objects-from-the-task-library/add-manual-tasks-and-blank-tasks
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/playbooks/build-your-playbook/add-objects-from-the-task-library/add-manual-tasks-and-blank-tasks
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/build-your-playbook/add-objects-from-the-task-library/add-manual-tasks-and-blank-tasks
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud, cortex-cloud-runtime
Summary: Add manual and blank tasks to a playbook.

Cortex Cloud supports task types for different playbook actions.

### Add a manual task

**Manual Tasks** lists playbooks in your Org repository and their manual tasks. These tasks do not run scripts and may require manual input.

By default, playbooks are sorted by their latest update. You can also sort playbooks alphabetically.

Step 1

In the **Task Library** pane, select **Manual Tasks**.

Step 2

Select a playbook to view its tasks.

Step 3

Drag the required task onto the playbook editor.

Step 4

Connect the added task by dragging a wire to it.

Step 5

Save the playbook.

A user icon identifies tasks that require manual input. Change the task settings to automate the task.

### Add a blank task

A **Blank Task** lets you create a custom task from scratch.

Step 6

In the **Task Library** pane, select **Blank Task**.

Step 7

In the **Task Details** pane, select a **Task Type**.

* **Standard task** — Confirm information or escalate a case.
* **Conditional task** — Validate values or parameters and direct the workflow.
* **Data Collection task** — Collect information from users in your organization.
* **Section Header** — Group related tasks and organize the playbook flow.

Step 8

Enter a meaningful name in **Task Name**.

Step 9

Configure settings for the selected task type.

See [Add objects from the Task Library]() for task type details.

Step 10

Select **Save**.

The task is added to the playbook editor.

Step 11

Connect tasks in their logical order by dragging a wire between them.

Step 12

Save the playbook.
