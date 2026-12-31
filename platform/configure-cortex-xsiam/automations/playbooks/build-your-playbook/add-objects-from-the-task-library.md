# Add objects from the Task Library
> Add tasks and automation objects from the playbook Task Library in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/automations/playbooks/build-your-playbook/add-objects-from-the-task-library, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/build-your-playbook/add-objects-from-the-task-library, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/playbooks/build-your-playbook/add-objects-from-the-task-library, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/playbooks/build-your-playbook/add-objects-from-the-task-library, cortex-agentix/configure-cortex-agentix/automations/playbooks/build-your-playbook/add-objects-from-the-task-library

[only XSIAM]

The Task Library displays tasks that call playbooks or scripts you have access to. If you do not have at least Viewer access to a playbook or script, the tasks that reference them will not appear in your library. If certain options are unavailable, contact your administrator. For more information, see [Access to playbooks and scripts](../access-to-playbooks.md).

The Task Library contains the following objects you can add to your playbook. For example, you can create new tasks from scripts, repurpose existing tasks, and use existing playbooks as sub-playbooks.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

The Task Library displays tasks that call playbooks or scripts you have access to. If you do not have at least Viewer access to a playbook or script, the tasks that reference them will not appear in your library. If certain options are unavailable, contact your administrator. For more information, see [Manage access to playbooks and scripts](../../../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-access-to-objects/manage-access-to-playbooks-and-scripts.md).

[/only]

The Task Library contains the following objects you can add to your playbook. For example, you can create new tasks from scripts, repurpose existing tasks, and use existing playbooks as sub-playbooks.

[only XSIAM XDR CLOUD-RT AGENTIX]

| Task Library Object | Action | Possible task types | See More |
|---|---|---|---|
| AI Prompts | Add tasks containing a natural language AI prompt with inputs and outputs that interact with the Cortex built-in LLM as part of your automation. |

- AI Prompt

| See [Add AI Prompt tasks](add-objects-from-the-task-library/add-ai-prompt-tasks.md). |
| Commands & Scripts | Add commands and scripts from integrations that you configure instances for as needed. |

- Standard task

- Conditional task

| See [Add commands and scripts](add-objects-from-the-task-library/add-commands-and-scripts.md). |
| Playbooks | Add sub-playbooks to your playbook from your Org repository or from the Playbooks Catalog. | Not relevant | See [Add sub-playbooks](add-objects-from-the-task-library/add-sub-playbooks.md). |
| Manual Tasks | Add tasks from playbooks in your Org repository. |

- Standard task

- Conditional task

- Data collection task

- Section Header task

[/only]

[only XSIAM]

| See [Add manual tasks and blank tasks](add-objects-from-the-task-library/add-manual-tasks-and-blank-tasks.md). |
| Header | Add section headers to organize your playbook. | Section Header task | See [Create a section header task](add-objects-from-the-task-library/create-a-section-header.md). |
| Blank Task | Create a new task from scratch. |

[/only]

[only XDR]

| See [Add manual and blank tasks](add-objects-from-the-task-library/add-manual-tasks-and-blank-tasks.md). |
| Header | Add section headers to organize your playbook. | Section Header task | See [Create a section header](add-objects-from-the-task-library/create-a-section-header.md). |
| Blank Task | Create a new task from scratch. |

[/only]

[only CLOUD-RT AGENTIX]

| See [Add manual tasks and blank tasks](add-objects-from-the-task-library/add-manual-tasks-and-blank-tasks.md). |
| Header | Add section headers to organize your playbook. | Section Header task | See [Create a section header](add-objects-from-the-task-library/create-a-section-header.md). |
| Blank Task | Create a new task from scratch. |

[/only]

[only XSIAM XDR CLOUD-RT AGENTIX]

- Standard task

- Conditional task

- Data collection task

- Section Header task

[/only]

[only XSIAM CLOUD-RT AGENTIX]

| See [Add manual tasks and blank tasks](add-objects-from-the-task-library/add-manual-tasks-and-blank-tasks.md). |

[/only]

[only XDR]

| See [Add manual and blank tasks](add-objects-from-the-task-library/add-manual-tasks-and-blank-tasks.md). |

[/only]

[only CLOUD-PM]

| Task Library Object | Action | Possible task types | See More |
|---|---|---|---|
| AI Prompts | Add tasks containing a natural language AI prompt with inputs and outputs that interact with the built-in LLM as part of your automation. | AI Prompt | [See topic](add-objects-from-the-task-library/add-ai-prompt-tasks.md). |
| Commands & Scripts | Add commands and scripts from integrations that you configure instances for as needed. | Standard task Conditional task
| [See topic](add-objects-from-the-task-library/add-commands-and-scripts.md). |
| Playbooks | Add sub-playbooks to your playbook from your Org repository or from the Playbooks Catalog. | Not relevant | [See topic](../../../../cases-and-issues/investigation-and-response/automation/playbooks/build-your-playbook/add-objects-from-the-task-library/add-sub-playbooks.md). |
| Manual Tasks | Add tasks from playbooks in your Org repository. | Standard task Conditional task Data collection task Section Header task
| [See topic](add-objects-from-the-task-library/add-manual-tasks-and-blank-tasks.md). |
| Header | Add section headers to organize your playbook. | Section Header task | [See topic](add-objects-from-the-task-library/create-a-section-header.md). |
| Blank Task | Create a new task from scratch. | Standard task Conditional task Data collection task Section Header task
| [See topic](add-objects-from-the-task-library/add-manual-tasks-and-blank-tasks.md). |

[/only]

### **Playbook task types**

Playbooks have different task types for each action you want to take. When you add an object from the Task Library, you associate it with a task type in the Task Details pane.

The possible task types are:

[only XSIAM AGENTIX]

| Task type | Description |
|---|---|
| Standard | Standard tasks can be configured to prompt for a response, such as prompting an analyst to verify the severity or classification of an issue before proceeding with automated actions. They can also be automated tasks such as parsing a file or enriching indicators.
Automated tasks are based on scripts that exist in the system. These scripts can be created by you or come out-of-the-box as part of a content pack. For example, the **`!ad-get-user`** command retrieves detailed information about a user account using the Active Directory Query V2 integration.
You can also automatically remediate an issue by interacting with a third-party integration, open tickets in a ticketing system such as Jira, or detonate a file using a sandbox.
|
| AI Prompt | AI tasks use natural language prompts to interact with the Cortex built-in LLM. You provide the inputs and the LLM generates the outputs.
AI tasks enable your playbook to perform complex analysis, generate reports, create emails, and generate responses dynamically.
|
| Conditional | Conditional tasks validate conditions based on values or parameters and take appropriate direction in the playbook workflow, like a decision tree in a flow chart.
For example, a conditional task may ask whether indicators are found. If yes, you can have a task to enrich them, and if not you can proceed to determine that the issue is not malicious. Alternatively, you can use conditional tasks to check if a certain integration is available and enabled in your system. If yes, you can use that integration to perform an action, and if not, you can continue on a different branch in the decision tree.
Conditional tasks can also be used to communicate with users through a single question survey, the answer to which determines how a playbook will proceed.
|
| Data Collection | Data collection tasks interact with users through a survey, for example to collect responses or escalate an issue.
All responses are collected and recorded in the issue context data, from a single user or multiple users. You can use the survey questions and answers as input for subsequent playbook tasks.
You can collect responses in custom fields, for example, a grid field.
|
| Section Header | Use a section header task to group related tasks to organize and manage the flow of your playbook.
Section headers can also be used for time tracking between phases in a playbook. This data can be used to display in dashboards and report time trends.
For example, in a phishing playbook you would have a section for the investigative phase of the playbook such as indicator enrichment, and a section for communication tasks with the user who reported the phishing.
You can easily navigate playbooks and focus on the parts you need to work on by collapsing and expanding playbook sections. Collapsing sections provides a condensed view of the playbook flow, reducing visual clutter and enabling quick access to specific sections. Expanding sections allows you to view or edit specific parts of a playbook while keeping the rest of the playbook compact and maintaining focus on the relevant playbook details. You can also hover over a section header to highlight all tasks under the section and easily identify the section scope.
|

[/only]

[only XDR CLOUD-PM CLOUD-RT]

| Task type | Description |
|---|---|
| Standard | Standard tasks can be configured to prompt for a response, such as prompting an analyst to verify the severity or classification of an issue before proceeding with automated actions. They can also be automated tasks such as parsing a file or enriching indicators.
Automated tasks are based on scripts that exist in the system. These scripts can be created by you or come out-of-the-box as part of a content pack. For example, the **`!ad-get-user`** command retrieves detailed information about a user account using the **Active Directory Query V2** integration.
You can also automatically remediate an issue by interacting with a third-party integration, open tickets in a ticketing system such as Jira, or detonate a file using a sandbox.
|
| AI Prompt | AI tasks use natural language prompts to interact with the Cortex built-in LLM. You provide the inputs and the LLM generates the outputs.
AI tasks enable your playbook to perform complex analysis, generate reports, create emails, and generate responses dynamically.
|
| Conditional | Conditional tasks validate conditions based on values or parameters and take appropriate direction in the playbook workflow, like a decision tree in a flow chart.
For example, a conditional task may ask whether indicators are found. If yes, you can have a task to enrich them, and if not you can proceed to determine that the issue is not malicious. Alternatively, you can use conditional tasks to check if a certain integration is available and enabled in your system. If yes, you can use that integration to perform an action, and if not, you can continue on a different branch in the decision tree.
Conditional tasks can also be used to communicate with users through a single question survey, the answer to which determines how a playbook will proceed.
|
| Data Collection | Data collection tasks interact with users through a survey, for example to collect responses or escalate an issue.
All responses are collected and recorded in the issue context data, from a single user or multiple users. You can use the survey questions and answers as input for subsequent playbook tasks.
You can collect responses in custom fields, for example, a grid field.
|
| Section Header | Use a section header task to group related tasks to organize and manage the flow of your playbook.
For example, in a phishing playbook you would have a section for the investigative phase of the playbook such as indicator enrichment, and a section for communication tasks with the user who reported the phishing.
You can easily navigate playbooks and focus on the parts you need to work on by collapsing and expanding playbook sections. Collapsing sections provides a condensed view of the playbook flow, reducing visual clutter and enabling quick access to specific sections. Expanding sections allows you to view or edit specific parts of a playbook while keeping the rest of the playbook compact and maintaining focus on the relevant playbook details. You can also hover over a section header to highlight all tasks under the section and easily identify the section scope.
|

[/only]

### Playbook task icons

[only XSIAM]

The different playbook tasks appear in the playbook editor with unique logos to more easily identify the task type and origin, for example, third-party integration commands, built-in scripts and tasks, and tasks requiring manual inputs.

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

The different playbook tasks appear in the playbook editor with unique logos to more easily identify the task type and origin, for example third-party integration commands, built-in scripts and tasks, and tasks requiring manual inputs.

[/only]

**Playbook task icons in the playbook editor**

[only XSIAM AGENTIX]

| Task | Description |
|---|---|
| .png?alt=media) | [icon: arrow]**Standard manual task**
An arrow with a light blue square background indicates a standard manual task. The following are kinds of standard tasks.

- Manual Standard task (no lightning bolt script logo):
These tasks are used where usually it's not possible to automate them. You can add comments, assign them to an owner, and set a due date. The analyst who is responsible for the investigation needs to complete the task before the playbook can continue running. A user icon ( [icon: user icon]) indicates the task requires manual inputs.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

| Task | Description |
|---|---|
| .png?alt=media) | [[icon: arrow]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/VLDwizakwZLR5qBQtZSJaQ-5CAbsl8idaK8R43ZLhoTOw)**Standard manual task**
An arrow with a light blue square background indicates a standard manual task. The following are kinds of standard tasks.

- Manual Standard task (no lightning bolt script logo):
These tasks are used where usually it's not possible to automate them. You can add comments, assign them to an owner, and set a due date. The analyst who is responsible for the investigation needs to complete the task before the playbook can continue running. A user icon ( [[icon: user icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/pGUex5j8fb50MJRq0seibw-5CAbsl8idaK8R43ZLhoTOw)) indicates the task requires manual inputs.

[/only]

- Automated Standard task (with lightning bolt script logo):
A single command or script that is set to automatically run when the playbook execution reaches this step. Some scripts need arguments in order to run - make sure to set them up properly. If left empty, the analyst who is responsible for the investigation will need to complete them so the script will run and the playbook can continue its execution.

- Automated Standard task (with Builtin logo):
A single system command or script that is set to automatically run when the playbook execution reaches this step. Some scripts need arguments in order to run - make sure to set them up properly. If left empty, the analyst who is responsible for the investigation will need to complete them so the script will run and the playbook can continue its execution.

- Automated Standard task (with Multi Command logo):
A generic single command or script that can be used with multiple integrations is set to automatically run when the playbook reaches this step. Some scripts need arguments in order to run - make sure to set them up properly. If left empty, the analyst who is responsible for the investigation will need to complete them so the script will run and the playbook can continue its execution.

[only XSIAM AGENTIX]

|
| .png?alt=media) | [icon: conditional icon]**Conditional task**
A diamond icon in a purple square background indicates a conditional task used as a decision tree in your playbook. The following are kinds of conditional tasks.

- Manual conditional task. A user icon ( [icon: user icon]) indicates the task requires manual input.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

|
| .png?alt=media) | [[icon: conditional icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/srSO45QH_4bNTBov8gFZhg-5CAbsl8idaK8R43ZLhoTOw)**Conditional task**
A diamond icon in a purple square background indicates a conditional task used as a decision tree in your playbook. The following are kinds of conditional tasks.

- Manual conditional task. A user icon ( [[icon: user icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/pGUex5j8fb50MJRq0seibw-5CAbsl8idaK8R43ZLhoTOw)) indicates the task requires manual input.

[/only]

- Automated conditional task (with the lightning bolt script logo).

- Automated conditional task that uses a system script (with the Builtin logo).

[only XSIAM AGENTIX]

|
| [icon: data collection task] | [icon: data collection icon]**Data collection task / Communication task**
The speech bubble in a turquoise background indicates a data collection task. This task prompts the receivers to respond to a multi-question form and submit replies, even if they are not Cortex users. A user icon ( [icon: user icon]) indicates the task requires manual input.
|
| [icon: sub playbook task] | [icon: sub playbook icon]**Sub-playbook task**
The workflow icon in a blue background indicates that the task is a playbook nested within the parent playbook. You can view the playbook by opening the task and selecting Open sub-playbook.
The red warning icon indicates the sub-playbook is not ready to use. Open it to review the errors.
|
| .png?alt=media) | **Task containing an error**
Scripts or sub-playbooks that have errors are designated by a red triangle. You need to open the script or sub-playbook to review the errors.
|
| .png?alt=media) | **Task containing a deprecated script or needs to be updated**
Scripts or sub-playbooks that have updates or are deprecated are designated by a yellow triangle. You need to update the scripts, integration commands, or sub-playbook tasks to their most current version.
|
| [icon: skip] | [icon: skip icon]**Set to skip**
For the debugger, when a task is set to skip, the skip icon will be orange.
|
| [icon: breakpoint] | [icon: breakpoint icon]**Breakpoint**
For the debugger, when the playbook reaches a breakpoint, the task has an orange line at the top to indicate the breakpoint.
|
| [icon: overriden] | [icon: overidden icon]**Overridden inputs or outputs**
For the debugger, when a task is set to have overridden inputs or outputs, the word Input or Output appears in orange.
|
| .png?alt=media) | [icon: pending icon]**Pending/in queue task**
When the playbook starts to run, all tasks that are about to be performed are grayed out.
|
| .png?alt=media) | [icon: running icon]**Running/ in progress task**
A spinning circle inside the gray square indicates a running/in progress task.
|
| .png?alt=media) | [icon: completed icon]**Completed task**
The green square indicates a completed task.
|
| .png?alt=media) | [icon: waiting icon]**Waiting task**
The orange square indicates that the task is pending action.
If you hover over the icon in the top left corner, details about the reason the task is in waiting mode appear.
The user icon ( [icon: user icon]) indicates the task requires you to open it and manually mark it as complete.
A speech bubble icon ([icon: bubble icon]) indicates the task is waiting for a questionnaire to be completed.
|
| .png?alt=media) | **Failed task**
The red warning icon indicates that the automation failed to complete as expected and requires manual inspection and troubleshooting. Contact your Cortex administrator.
If you hover on the icon in the top left corner, details about the specific problem appear.
If a red warning icon is paired with the clock icon ([icon: hourglass icon]), the task’s SLA is overdue.
|
| [icon: skipped] | [icon: skipped icon]**Skipped task**
The task will look faded to indicate it was not executed. This can happen if this task was set to be skipped when an error occurs, or if it is in a branch that was not executed if a condition wasn’t met.
|

[/only]

[only XDR CLOUD-PM]

|
| [[icon: data collection task]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/jvDLsotBueNdRkSTewNyfQ-5CAbsl8idaK8R43ZLhoTOw) | [[icon: data collection icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/yAKANOZXiEgEqKN81Ojynw-5CAbsl8idaK8R43ZLhoTOw)**Data collection task / Communication task**
The speech bubble in a turquoise background indicates a data collection task. This task prompts the receivers to respond to a multi-question form and submit replies, even if they are not Cortex users. A user icon ( [[icon: user icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/pGUex5j8fb50MJRq0seibw-5CAbsl8idaK8R43ZLhoTOw)) indicates the task requires manual input.
|
| [[icon: sub playbook task]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/N2GX_t~yLgmLUQ8c7Oy3VQ-5CAbsl8idaK8R43ZLhoTOw) | [[icon: sub playbook icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/t~rntdorHZ~fXxUsJAZLYQ-5CAbsl8idaK8R43ZLhoTOw)**Sub-playbook task**
The workflow icon in a blue background indicates that the task is a playbook nested within the parent playbook. You can view the playbook by opening the task and selecting Open sub-playbook.
The red warning icon indicates the sub-playbook is not ready to use. Open it to review the errors.
|
| .png?alt=media) | **Task containing an error**
Scripts or sub-playbooks that have errors are designated by a red triangle. You need to open the script or sub-playbook to review the errors.
|
| .png?alt=media) | **Task containing a deprecated script or needs to be updated**
Scripts or sub-playbooks that have updates or are deprecated are designated by a yellow triangle. You need to update the scripts, integration commands, or sub-playbook tasks to their most current version.
|
| [[icon: skip]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/ezgiGC4h78N5vlBkp2Aohw-5CAbsl8idaK8R43ZLhoTOw) | [[icon: skip icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/J76y2dHmBVXyKpa8yOCXkA-5CAbsl8idaK8R43ZLhoTOw)**Set to skip**
For the debugger, when a task is set to skip, the skip icon will be orange.
|
| [[icon: breakpoint]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/ZUz1BTrUdf8mdrodZ87CxQ-5CAbsl8idaK8R43ZLhoTOw) | [[icon: breakpoint icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/N0vpf5Inmmtj_JobmYhBTg-5CAbsl8idaK8R43ZLhoTOw)**Breakpoint**
For the debugger, when the playbook reaches a breakpoint, the task has an orange line at the top to indicate the breakpoint.
|
| [[icon: overriden]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/9HD17QO4kP5jICF3S4Od7A-5CAbsl8idaK8R43ZLhoTOw) | [[icon: overidden icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/C7VnPrmT~yziIY3ancQbLQ-5CAbsl8idaK8R43ZLhoTOw)**Overridden inputs or outputs**
For the debugger, when a task is set to have overridden inputs or outputs, the word Input or Output appears in orange.
|
| .png?alt=media) | [[icon: pending icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/BzqGUtbsuEawa1Ct8LIDGA-5CAbsl8idaK8R43ZLhoTOw)**Pending/in queue task**
When the playbook starts to run, all tasks that are about to be performed are grayed out.
|
| .png?alt=media) | [[icon: running icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/K46NX1RcM9Lbh3dhDXAYEQ-5CAbsl8idaK8R43ZLhoTOw)**Running/ in progress task**
A spinning circle inside the gray square indicates a running/in progress task.
|
| .png?alt=media) | [[icon: completed icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/Ln5ALSsMXmyPQoztPnAkzw-5CAbsl8idaK8R43ZLhoTOw)**Completed task**
The green square indicates a completed task.
|
| .png?alt=media) | [[icon: waiting icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/iW2gnMYvOKtcDbrAVbUfqw-5CAbsl8idaK8R43ZLhoTOw)**Waiting task**
The orange square indicates that the task is pending action.
If you hover over the icon in the top left corner, details about the reason the task is in waiting mode appear.
The user icon ( [[icon: user icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/pGUex5j8fb50MJRq0seibw-5CAbsl8idaK8R43ZLhoTOw)) indicates the task requires you to open it and manually mark it as complete.
A speech bubble icon ([[icon: bubble icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/6_g0iFcyfpHLV7iyFtPNEg-5CAbsl8idaK8R43ZLhoTOw)) indicates the task is waiting for a questionnaire to be completed.
|
| .png?alt=media) | **Failed task**
The red warning icon indicates that the automation failed to complete as expected and requires manual inspection and troubleshooting. Contact your Cortex administrator.
If you hover on the icon in the top left corner, details about the specific problem appear.
If a red warning icon is paired with the clock icon ([[icon: hourglass icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/KVdHqI38vj16ouY0CTsoSQ-5CAbsl8idaK8R43ZLhoTOw)), the task’s SLA is overdue.
|
| [[icon: skipped]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/S4pHt6n9FhljE~EBqSe9OQ-5CAbsl8idaK8R43ZLhoTOw) | [[icon: skipped icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/6sXf5c8oaJ1~3LP~JZOy8w-5CAbsl8idaK8R43ZLhoTOw)**Skipped task**
The task will look faded to indicate it was not executed. This can happen if this task was set to be skipped when an error occurs, or if it is in a branch that was not executed if a condition wasn’t met.
|

[/only]

[only CLOUD-RT]

|
| [icon: data collection task] | [[icon: data collection icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/yAKANOZXiEgEqKN81Ojynw-5CAbsl8idaK8R43ZLhoTOw)**Data collection task / Communication task**
The speech bubble in a turquoise background indicates a data collection task. This task prompts the receivers to respond to a multi-question form and submit replies, even if they are not Cortex users. A user icon ( [[icon: user icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/pGUex5j8fb50MJRq0seibw-5CAbsl8idaK8R43ZLhoTOw)) indicates the task requires manual input.
|
| [icon: sub playbook task] | [[icon: sub playbook icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/t~rntdorHZ~fXxUsJAZLYQ-5CAbsl8idaK8R43ZLhoTOw)**Sub-playbook task**
The workflow icon in a blue background indicates that the task is a playbook nested within the parent playbook. You can view the playbook by opening the task and selecting Open sub-playbook.
The red warning icon indicates the sub-playbook is not ready to use. Open it to review the errors.
|
| .png?alt=media) | **Task containing an error**
Scripts or sub-playbooks that have errors are designated by a red triangle. You need to open the script or sub-playbook to review the errors.
|
| .png?alt=media) | **Task containing a deprecated script or needs to be updated**
Scripts or sub-playbooks that have updates or are deprecated are designated by a yellow triangle. You need to update the scripts, integration commands, or sub-playbook tasks to their most current version.
|
| [icon: skip] | [[icon: skip icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/J76y2dHmBVXyKpa8yOCXkA-5CAbsl8idaK8R43ZLhoTOw)**Set to skip**
For the debugger, when a task is set to skip, the skip icon will be orange.
|
| [icon: breakpoint] | [[icon: breakpoint icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/N0vpf5Inmmtj_JobmYhBTg-5CAbsl8idaK8R43ZLhoTOw)**Breakpoint**
For the debugger, when the playbook reaches a breakpoint, the task has an orange line at the top to indicate the breakpoint.
|
| [icon: overriden] | [[icon: overidden icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/C7VnPrmT~yziIY3ancQbLQ-5CAbsl8idaK8R43ZLhoTOw)**Overridden inputs or outputs**
For the debugger, when a task is set to have overridden inputs or outputs, the word Input or Output appears in orange.
|
| .png?alt=media) | [[icon: pending icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/BzqGUtbsuEawa1Ct8LIDGA-5CAbsl8idaK8R43ZLhoTOw)**Pending/in queue task**
When the playbook starts to run, all tasks that are about to be performed are grayed out.
|
| .png?alt=media) | [[icon: running icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/K46NX1RcM9Lbh3dhDXAYEQ-5CAbsl8idaK8R43ZLhoTOw)**Running/ in progress task**
A spinning circle inside the gray square indicates a running/in progress task.
|
| .png?alt=media) | [[icon: completed icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/Ln5ALSsMXmyPQoztPnAkzw-5CAbsl8idaK8R43ZLhoTOw)**Completed task**
The green square indicates a completed task.
|
| .png?alt=media) | [[icon: waiting icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/iW2gnMYvOKtcDbrAVbUfqw-5CAbsl8idaK8R43ZLhoTOw)**Waiting task**
The orange square indicates that the task is pending action.
If you hover over the icon in the top left corner, details about the reason the task is in waiting mode appear.
The user icon ( [[icon: user icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/pGUex5j8fb50MJRq0seibw-5CAbsl8idaK8R43ZLhoTOw)) indicates the task requires you to open it and manually mark it as complete.
A speech bubble icon ([[icon: bubble icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/6_g0iFcyfpHLV7iyFtPNEg-5CAbsl8idaK8R43ZLhoTOw)) indicates the task is waiting for a questionnaire to be completed.
|
| .png?alt=media) | **Failed task**
The red warning icon indicates that the automation failed to complete as expected and requires manual inspection and troubleshooting. Contact your Cortex Cloud administrator.
If you hover on the icon in the top left corner, details about the specific problem appear.
If a red warning icon is paired with the clock icon ([[icon: hourglass icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/KVdHqI38vj16ouY0CTsoSQ-5CAbsl8idaK8R43ZLhoTOw)), the task’s SLA is overdue.
|
| [icon: skipped] | [[icon: skipped icon]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/5CAbsl8idaK8R43ZLhoTOw/6sXf5c8oaJ1~3LP~JZOy8w-5CAbsl8idaK8R43ZLhoTOw)**Skipped task**
The task will look faded to indicate it was not executed. This can happen if this task was set to be skipped when an error occurs, or if it is in a branch that was not executed if a condition wasn’t met.
|

[/only]
