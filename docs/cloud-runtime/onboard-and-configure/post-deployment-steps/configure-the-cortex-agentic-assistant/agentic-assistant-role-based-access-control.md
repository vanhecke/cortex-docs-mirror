# Agentic Assistant role-based access control

Path: Cortex Cloud Runtime Security > Onboard and Configure > Post-deployment steps > Configure the Cortex Agentic Assistant > Agentic Assistant role-based access control
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/post-deployment-steps/configure-the-cortex-agentic-assistant/agentic-assistant-role-based-access-control
Products: cortex-cloud-runtime, cortex-cloud
Summary: Configure permissions to access Cortex Agentic Assistant features.
Instance and Account admins have full control over the permissions and access that users have to the Cortex Agentic Assistant. Cortex XSIAM uses role-based access control (RBAC) to manage access to the chat, as well as access to view, create, edit, delete, disable, and enable Agents and Actions in the Agentic Assistant Hub.

By default, Instance and Account admins have full view/edit permissions enabled. When editing or creating other roles, in the **Cortex Agentic Assistant** → **Agents** section, you can select the following:

- View/Edit: **Interact with agents**: Users can:
- Trigger Agents in the Cortex Agentic Assistant.
- Access their own agents, public agents, and system agents.
- Manage script development using the Automation Engineer agent.
- Manage playbook development using the Automation Engineer agent (preview).
- View/Edit: Trigger Agents in the Cortex Agentic Assistant.
- View/Edit: Access their own agents, public agents, and system agents.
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

> **Note:** Agents are limited by the individual permissions of the user. For example, if users do not have sufficient permissions to isolate an endpoint, they cannot use an agent to isolate an endpoint.
>
> **Note:** The execution of system or custom actions that are based on integration commands can be restricted to specific roles using [integration permissions](../../../cortex-cloud-data-sources-and-connectors/administration-and-troubleshooting/integrations/configure-integration-permissions.md).
