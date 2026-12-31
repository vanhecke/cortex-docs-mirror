# AI Prompts
> Configure AI Prompts permissions in Cortex.
Applies to: XSIAM XDR
Other versions: AGENTIX `../../../configure-cortex-agentix/automations/ai-prompts.md`; AGENTIX `../../../configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/cortex-agentic-assistant-permissions/ai-prompts.md`; CLOUD-PM CLOUD-RT `../../../cases-and-issues/investigation-and-response/automation/ai-prompts.md`; XDR `../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/ai-prompts.md`; XSIAM `../../../configure-cortex-xsiam/automations/ai-prompts.md`
src: cortex-xsiam/reference-and-developer-docs/role-based-access-control/cortex-agentic-assistant-permissions/ai-prompts, cortex-xdr/reference-and-developer-docs/role-based-access-control/cortex-agentic-assistant-permissions/ai-prompts

[only XDR]

**AI Prompts**

[/only]

Controls access to the AI Prompts Library (**Investigation & Response** → **Automation** → **AI Prompts**), where users create and manage reusable prompt templates (including system instructions and few-shot examples) used to guide the LLM's behavior.

**Warning:**
### Caution

To effectively embed AI Prompts directly into playbook workflows, users must be granted the Manage prompts in playbook editor checkbox, and they must also hold View/Edit permissions for the Playbooks module.

For more information, see [AI prompts role-based access control](../../../configure-cortex-xsiam/automations/ai-prompts.md).

| Permission | Description | Roles Example |
|---|---|---|
| None | No access to the **AI Prompts** page and can't see prompts in the Playbook editor. | SOC Tier-1 Analyst: No need to access AI prompts. They consume agent capabilities through the Agentic Assistant chat interface, not through prompt management. |
| View | Read-only access to the **AI Prompts** page and can view prompts in the Playbook editor. | SOC Tier-2, Tier-3 Analysts and Threat Hunters: Need visibility to understand the capabilities and logic of the AI assistants they use |
| View/Edit | Users can do everything in View. When set to View/Edit, the following action checkboxes become available:

- Manage prompts library

- Manage prompts in playbook editor

| Security Engineer: Full View/Edit with both checkboxes enabled. They are the primary builders of AI prompts and playbook AI tasks. They create, test, and maintain the prompt library and embed AI tasks into playbook workflows. |

**AI Prompt Sub-permissions**

| Sub-permission | Description |
|---|---|
| Manage prompts library | Controls whether users can create, view, edit, duplicate, and delete prompts on the **AI Prompts** page.

- Checked: The user has full edit access to the **AI Prompts** page, such as create, edit, delete, edit, and save prompts. All management buttons and menu options are visible and functional.

- Unchecked: The user has read-only access to the **AI Prompts** page (equivalent to View level).

|
| Manage prompts in playbook editor | Controls the ability to use and manage AI prompts directly within the playbook editor, enabling inline AI task configuration in playbook workflows.

- Checked: The user has full edit access to AI prompt tasks in the Playbook editor, such as adding AI tasks to playbooks, configuring AI task arguments, outputs, and timeout settings.

- Unchecked: The user has read-only access to prompts in the Playbook editor. The user can't create, edit, save, or delete AI prompt tasks.

**Note**
You need to add Playbooks View/Edit permission to edit playbooks.
|

**Required and recommended permissions**

Consider adding the following permissions:

| Permission | Permission Level | Reason |
|---|---|---|
| Scripts | Enabled or Enabled with checkboxes selected |

- Enabled: Required for Playbook editor checkbox. The AI prompt tasks in playbooks depend on the script infrastructure.

- Enabled with checkboxes selected: Strongly recommended to create pre/post scripts for AI prompts.

|
| Playbooks | Enabled or Enabled with checkboxes selected |

- Enabled: Required for Playbook editor checkbox. Must be able to view playbooks to see AI tasks.

- Enabled with checkboxes selected: Required for Playbook editor checkbox. Must be able to edit playbooks to add/modify AI tasks.

|
| Marketplace | View/Edit | Recommended to install content packs that include AI prompt templates. |
| Query Center | View | Recommended. Some AI prompts generate or reference XQL queries. |
