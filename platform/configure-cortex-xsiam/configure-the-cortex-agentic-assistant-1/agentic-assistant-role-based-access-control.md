# Agentic Assistant role-based access control
> Configure Cortex role-based access for Agentic Assistant features.
Applies to: XSIAM CLOUD-RT AGENTIX
Other versions: CLOUD-PM `../../onboard-and-configure/post-deployment-steps/configure-the-cortex-agentic-assistant/agentic-assistant-role-based-access-control.md`; XDR `../../configure-cortex-xdr/configure-and-deploy-cortex-xdr/configure-the-cortex-agentic-assistant/agentic-assistant-role-based-access-control.md`
src: cortex-xsiam/configure-cortex-xsiam/configure-the-cortex-agentic-assistant-1/agentic-assistant-role-based-access-control, cortex-cloud-runtime-security/onboard-and-configure/post-deployment-steps/configure-the-cortex-agentic-assistant/agentic-assistant-role-based-access-control, cortex-agentix/configure-cortex-agentix/configure-the-cortex-agentic-assistant/agentic-assistant-role-based-access-control

Instance and Account admins have full control over the permissions and access that users have to the Cortex Agentic Assistant. Cortex uses role-based access control (RBAC) to manage access to the chat, as well as access to view, create, edit, delete, disable, and enable Agents and Actions in the Agentic Assistant Hub.

By default, Instance and Account admins have full view/edit permissions enabled. When editing or creating other roles, in the **Cortex Agentic Assistant** → **Agents** section, you can select the following:

[only XSIAM AGENTIX]

| Permission | Description |
|---|---|
| View/Edit | If you select only this permission, the user role can see actions and public agents in the Agentic Assistant Hub but can't interact with agents.
You can also select the following permissions:

[/only]

[only CLOUD-RT]

| Permission | Description |
|---|---|
| View/Edit | When selected (and nothing else is checked in this section), the user role can only see actions and public agents in the Agentic Assistant Hub, but cannot interact with agents.
You can also select the following permissions:

[/only]

- **Interact with agents**: Users can:

[only XSIAM AGENTIX]

- Trigger agents and send messages in the Cortex Agentic Assistant.

- Approve or decline sensitive actions in the Cortex Agentic Assistant.

- Use their own agents, public agents, and system agents.

[/only]

[only CLOUD-RT]

- Trigger Agents in the Cortex Agentic Assistant.

- Access their own agents, public agents, and system agents.

[/only]

- Manage script development using the Automation Engineer agent.

- Manage playbook development using the Automation Engineer agent (preview).

- **Manage actions**: Users can view, create, update, and delete actions.

- **Manage agents**: Users can view, create, update, and delete their own custom agents.

- **Agents admin**: Users can:

- View, create, update, and delete all actions and agents.

- Enable or disable system actions and agents.

- Attach system knowledge to custom agents and view all documents uploaded within the **Knowledge Center** (preview).

|
| View | N/A |
| None | The user role does not see any agents and can’t use the chat. The Agentic Assistant Hub is not visible to the user. Cortex Agentic Assistant is only available for navigation and insights. |

[only XSIAM]

**Note:**
Agents are limited by the permissions of the user who interacts with them. For example, if you don't have permission to isolate an endpoint, you can't use an agent to isolate an endpoint. When an automation rule triggers an agent, the agent runs with administrator permissions. It can use only the actions assigned to it, and sensitive actions still require approval.

[/only]

[only AGENTIX]

**Note:**
Agents are limited by the permissions of the user who interacts with them. For example, if you don't have permission to revoke user access, you can't use an agent to revoke user access. When an automation rule triggers an agent, the agent runs with administrator permissions. It can use only the actions assigned to it, and sensitive actions still require approval.

[/only]

[only XSIAM AGENTIX]

If you disable an agent, users can't send messages in existing conversations with that agent, and automation rules that use the agent don't complete.

[/only]

[only CLOUD-RT]

**Note:**
Agents are limited by the individual permissions of the user. For example, if users do not have sufficient permissions to isolate an endpoint, they cannot use an agent to isolate an endpoint.

[/only]

The execution of system or custom actions that are based on integration commands can be restricted to specific roles using [integration permissions](../cortex-xsiam-data-sources/administration-and-troubleshooting.md).
