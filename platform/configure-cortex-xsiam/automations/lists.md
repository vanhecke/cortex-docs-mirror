# Lists
> Use Cortex lists to store data for playbooks and scripts.
Applies to: XSIAM AGENTIX
Other versions: XDR CLOUD-PM CLOUD-RT `../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/lists.md`
src: cortex-xsiam/configure-cortex-xsiam/automations/lists, cortex-agentix/configure-cortex-agentix/automations/lists

Create and edit lists for use in playbooks and scripts.

[only XSIAM]

A list is a data container for storing data and is mainly used in [playbooks](playbooks.md) and [scripts](scripts.md), but can be accessed anywhere the context button appears (double curly brackets). For example, in a playbook task, access the data in a list via the context button under **Lists**, or by using the path `${lists.<list_name>}`. Different types of data can be stored in a list, for example, text, strings, numbers, Markdown, HTML, CSS, and JSON objects.

[/only]

[only AGENTIX]

A list is a data container for storing data and is mainly used in [playbooks](../../configure-cortex-agentix/automations/playbooks/playbooks-overview.md) and [scripts](scripts.md) but can be accessed anywhere the context button appears (double-curly brackets). For example, in a playbook task, access the data in a list via the context button under **Lists**, or by using the path `${lists.<list_name>}`. Different types of data can be stored in a list, for example, text, string, numbers, Markdown, HTML, CSS, and JSON objects.

[/only]

**Note:**
The maximum size of a list is 209715 characters.

**Use cases**

The following are use cases for lists:

[only XSIAM]

* **Defining HTML templates**: An HTML template can be defined as part of a communication task.
* **Configuring Automation Exclusion Policies**: Create lists of critical assets that should be excluded from automated remediation. For more information, see [Manage automation exclusion policies](automation-exclusion-center/manage-automation-exclusion-policies.md).
* **Organizing network security**: Use lists to keep track of internal networks and their corresponding IP addresses. Compare them to a set list to ensure only authorized connections are allowed through.
* **Storing data objects**: For example, a list of URLs, which you can call as an input for scripts and playbooks.
* **Prioritizing issue response**: Create lists to identify critical assets, such as important users or servers. This helps improve issue management by prioritizing the most important issues.

[/only]

[only AGENTIX]

* **Defining HTML templates**: An HTML template can be defined as part of a communication task.
* **Configuring Automation Exclusion Policies**: Create lists of critical assets that should be excluded from automated remediation. For more information, see [Manage automation exclusion policies](automation-exclusion-center/manage-automation-exclusion-policies.md).
* **Organizing Network Security**: Use lists to keep track of internal networks and their corresponding IP addresses. Compare them to a set list to ensure only authorized connections are allowed through.
* **Storing Data Objects**: For example, a list of URLs, which you can call as an input for scripts and playbooks.
* **Prioritizing issue response**: Create lists to identify critical assets, such as important users or servers. This helps improve issue management by prioritizing the most important issues.

[/only]

**Warning:**
To open and read a list, the user role requires view permission for Scripts. To create, edit, save, or delete a list, the user role requires View/Edit permission for Cases & Issues. When creating a list, users can further restrict a list based on user roles.
