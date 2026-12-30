# Agentic Assistant role-based access control

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Configure the Cortex Agentic Assistant > Agentic Assistant role-based access control
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/configure-the-cortex-agentic-assistant/agentic-assistant-role-based-access-control
Products: cortex-agentix
Summary: Configure role-based access for Cortex Agentic Assistant agents, actions, and chat in Cortex AgentiX.
Instance and Account admins have full control over the permissions and access that users have to the Cortex Agentic Assistant. Cortex AgentiX uses role-based access control (RBAC) to manage access to the chat, as well as access to view, create, edit, delete, disable, and enable Agents and Actions in the Agentic Assistant Hub.

By default, Instance and Account admins have full view/edit permissions enabled. When editing or creating other roles, in the **Cortex Agentic Assistant** → **Agents** section, you can select the following:

- View/Edit: **Interact with agents**: Users can:
- Trigger agents and send messages in the Cortex Agentic Assistant.
- Approve or decline sensitive actions in the Cortex Agentic Assistant.
- Use their own agents, public agents, and system agents.
- Manage script development using the Automation Engineer agent.
- Manage playbook development using the Automation Engineer agent (preview).
- View/Edit: Trigger agents and send messages in the Cortex Agentic Assistant.
- View/Edit: Approve or decline sensitive actions in the Cortex Agentic Assistant.
- View/Edit: Use their own agents, public agents, and system agents.
- View/Edit: Manage script development using the Automation Engineer agent.
- View/Edit: Manage playbook development using the Automation Engineer agent (preview).
- View/Edit: **Manage actions**: Users can view, create, update, and delete actions.
- View/Edit: **Manage agents**: Users can view, create, update, and delete their own custom agents.
- View/Edit: **Agents admin**: Users can:
- View, create, update, and delete all actions and agents.
- Enable or disable system actions and agents.
- Attach system knowledge to custom agents and view all documents uploaded within the **Knowledge Center** (preview).
- View/Edit: View, create, update, and delete all actions and agents.
- View/Edit: Enable or disable system actions and agents.
- View/Edit: Attach system knowledge to custom agents and view all documents uploaded within the **Knowledge Center** (preview).
- View: N/A
- None: The user role does not see any agents and can’t use the chat. The Agentic Assistant Hub is not visible to the user. Cortex Agentic Assistant is only available for navigation and insights.

> **Note:** Agents are limited by the permissions of the user who interacts with them. For example, if you don't have permission to revoke user access, you can't use an agent to revoke user access. When an automation rule triggers an agent, the agent runs with administrator permissions. It can use only the actions assigned to it, and sensitive actions still require approval.
>
> **Note:** If you disable an agent, users can't send messages in existing conversations with that agent, and automation rules that use the agent don't complete.
>
> **Note:** The execution of system or custom actions that are based on integration commands can be restricted to specific roles using [integration permissions](../users-and-roles-management/roles-management/role-permissions-by-component/configuration-permissions/integrations-permissions.md).
