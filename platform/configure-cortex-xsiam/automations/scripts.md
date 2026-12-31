# Scripts
> Create and manage Cortex scripts for automation and response workflows.
Applies to: XSIAM AGENTIX
Other versions: XDR CLOUD-PM CLOUD-RT `../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/scripts.md`
src: cortex-xsiam/configure-cortex-xsiam/automations/scripts, cortex-agentix/configure-cortex-agentix/automations/scripts

Automation scripts are individual code entities used to perform specific actions within a playbook or as standalone commands in the CLI. On the **Scripts** page (Investigation & Response → **Automation** → **Scripts**), you can view, edit, and create scripts in JavaScript, Python, or PowerShell.

Scripts can access all APIs, including cases and investigations, and share data in the War Room. Scripts can receive and access arguments and can be password-protected.

**Note:**
Prerequisites

[only XSIAM]

If your user role is a predefined administrator role, such as instance Administrator, you already have the permissions needed to work with scripts and no further configuration is required.\
If you use a custom role, an administrator must grant the following RBAC permissions. Some permissions depend on others, so set them in this order:

[/only]

[only AGENTIX]

If your user role is a predefined administrator role, such as instance Administrator, you already have the permissions needed to work with scripts and no further configuration is required. If you use a custom role, an administrator must grant the following RBAC permissions. Some permissions depend on others, so set them in this order:

[/only]

1. **Scripts** (**Investigation & Response** → **Automations**): Set to **Enabled**. You can't enable **Playbooks** until **Scripts** is enabled. Role-level permissions determine your ability to create new scripts or edit those marked as **Public**. For detailed information on the access model, see [Access to scripts](scripts/access-to-scripts.md).
2. **Playbooks** (**Investigation & Response** → **Automations**): Set to **Enabled**.
3. **Cases and Issues** (**Cases & Issues**): Set to **View** or **View/Edit**. You need this to view the results of scripts executed within an investigation.

If your scripts use secrets from the credential store, your user role needs at least **View** permission for **Credentials**. If it is set to **None**:

* Calls that retrieve a secret, such as Python SDK commands or their JavaScript equivalents, return an unauthorized error or an empty result.
* You can't select or reference stored credentials when you test scripts in the Playground.

To remove script access from a role completely, change the permissions in this order:

1. Set **Playbooks** to **Disabled**.
2. Set **Playground** to **None**.
3. Set **Scripts** to **Disabled**.

For more information about script permissions, see [Script permissions](../../reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/automation-permissions/script-permissions.md).

### **Automation Engineer agent**

Use the AI-powered Automation Engineer agent to simplify Python script creation and management through an intuitive, interactive experience. It enables you to generate, modify, and query automation scripts with the Cortex Agentic Assistant natural language chat prompt. For example, within the chat, you can ask the agent to explain the specific script currently open or pose general technical questions regarding script logic.

For more details about using the Automation Engineer agent, see [Accelerate script development using the Automation Engineer agent](scripts/accelerate-script-development-using-the-automation-engineer-agent.md).

[only XSIAM]

**Warning:**
The Automation Engineer agent is available when the **Agentic Assistant** feature is enabled, for users with script editing permissions. For more information, see Cortex Agentic Assistant and [Cortex Agentic Assistant permissions](../../reference-and-developer-docs/role-based-access-control/cortex-agentic-assistant-permissions.md).

[/only]
