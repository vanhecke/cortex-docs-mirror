# AI Prompts

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Users and roles management > Roles management > Role permissions by component > Cortex Agentic Assistant permissions > AI Prompts
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/cortex-agentic-assistant-permissions/ai-prompts
Products: cortex-agentix
Summary: Configure AI Prompt Library permissions for creating reusable prompts and managing AI tasks in Cortex AgentiX playbooks.
Controls access to the AI Prompts Library (**Investigation & Response** → **Automation** → **AI Prompts**), where users create and manage reusable prompt templates (including system instructions and few-shot examples) used to guide the LLM's behavior.

> **Warning:** ### Caution
>
> **Warning:** To effectively embed AI Prompts directly into playbook workflows, users must be granted the Manage prompts in playbook editor checkbox, and they must also hold View/Edit permissions for the Playbooks module.

For more information, see [AI prompts role-based access control](../../../../automations/ai-prompts/ai-prompts-role-based-access-control.md).

- None: No access to the **AI Prompts** page and can't see prompts in the Playbook editor. — SOC Tier-1 Analyst: No need to access AI prompts. They consume agent capabilities through the Agentic Assistant chat interface, not through prompt management.
- View: Read-only access to the **AI Prompts** page and can view prompts in the Playbook editor. — SOC Tier-2, Tier-3 Analysts and Threat Hunters: Need visibility to understand the capabilities and logic of the AI assistants they use
- View/Edit: Manage prompts library
- View/Edit: Manage prompts in playbook editor

### AI Prompt Sub-permissions

- Manage prompts library: Checked: The user has full edit access to the **AI Prompts** page, such as create, edit, delete, edit, and save prompts. All management buttons and menu options are visible and functional.
- Manage prompts library: Unchecked: The user has read-only access to the **AI Prompts** page (equivalent to View level).
- Manage prompts in playbook editor: Checked: The user has full edit access to AI prompt tasks in the Playbook editor, such as adding AI tasks to playbooks, configuring AI task arguments, outputs, and timeout settings.
- Manage prompts in playbook editor: Unchecked: The user has read-only access to prompts in the Playbook editor. The user can't create, edit, save, or delete AI prompt tasks.
> You need to add Playbooks View/Edit permission to edit playbooks.
 |

**Required and recommended permissions**

Consider adding the following permissions:

- Scripts: Enabled: Required for Playbook editor checkbox. The AI prompt tasks in playbooks depend on the script infrastructure.
- Enabled with checkboxes selected: Strongly recommended to create pre/post scripts for AI prompts.
         |
| Playbooks    | Enabled or Enabled with checkboxes selected | - Enabled: Required for Playbook editor checkbox. Must be able to view playbooks to see AI tasks.
- Enabled with checkboxes selected: Required for Playbook editor checkbox. Must be able to edit playbooks to add/modify AI tasks.
 |
| Marketplace  | View/Edit                                   | Recommended to install content packs that include AI prompt templates.                                                                                                                                                                                    |
| Query Center | View                                        | Recommended. Some AI prompts generate or reference XQL queries.                                                                                                                                                                                           |
