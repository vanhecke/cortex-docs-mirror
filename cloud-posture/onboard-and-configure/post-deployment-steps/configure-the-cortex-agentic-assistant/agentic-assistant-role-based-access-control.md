---
description: Configure permissions to access Cortex Agentic Assistant features.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Agentic Assistant role-based access control

Instance and Account admins have full control over the permissions and access that users have to the Cortex Agentic Assistant. Cortex XSIAM uses role-based access control (RBAC) to manage access to the chat, as well as access to view, create, edit, delete, disable, and enable Agents and Actions in the Agentic Assistant Hub.

By default, Instance and Account admins have full view/edit permissions enabled. When editing or creating other roles, in the **Cortex Agentic Assistant** → **Agents** section, you can select the following:

<table><thead><tr><th width="173">Permission</th><th>Description</th></tr></thead><tbody><tr><td>View/Edit</td><td><p>When selected (and nothing else is checked in this section), the user role can only see actions and public agents in the Agentic Assistant Hub, but cannot interact with agents.</p><p>You can also select the following permissions:</p><ul><li><p><strong>Interact with agents</strong>: Users can:</p><ul><li>Trigger Agents in the Cortex Agentic Assistant.</li><li>Access their own agents, public agents, and system agents.</li><li>Manage script development using the Automation Engineer agent.</li><li>Manage playbook development using the Automation Engineer agent (preview).</li></ul></li><li><strong>Manage actions</strong>: Users can view, create, update, and delete actions.</li><li><strong>Manage agents</strong>: Users can view, create, update, and delete their own custom agents.</li><li><p><strong>Agents admin</strong>: Users can:</p><ul><li>View, create, update, and delete all actions and agents.</li><li>Enable or disable system actions and agents.</li><li>Attach system knowledge to custom agents and view all documents uploaded within the <strong>Knowledge Center</strong> (preview).</li></ul></li></ul></td></tr><tr><td>View</td><td>N/A</td></tr><tr><td>None</td><td>The user role does not see any agents and can’t use the chat. The Agentic Assistant Hub is not visible to the user. Cortex Agentic Assistant is only available for navigation and insights.</td></tr></tbody></table>

{% hint style="info" %}
Agents are limited by the individual permissions of the user. For example, if users do not have sufficient permissions to isolate an endpoint, they cannot use an agent to isolate an endpoint.

The execution of system or custom actions that are based on integration commands can be restricted to specific roles using [integration permissions](https://app.gitbook.com/s/ocwvgxtzkvBHMLbPsZuG/configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/configuration-permissions/integrations-permissions).
{% endhint %}
