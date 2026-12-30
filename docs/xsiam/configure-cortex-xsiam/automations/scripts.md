# Scripts

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Automations > Scripts
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/automations/scripts
Products: cortex-xsiam
Summary: Create and manage Cortex XSIAM scripts for automation and response workflows.
Automation scripts are individual code entities used to perform specific actions within a playbook or as standalone commands in the CLI. On the **Scripts** page (Investigation & Response → **Automation** → **Scripts**), you can view, edit, and create scripts in JavaScript, Python, or PowerShell.

Scripts can access all APIs, including cases and investigations, and share data in the War Room. Scripts can receive and access arguments and can be password-protected.

> **Note:** Prerequisites
>
> **Note:** If your user role is a predefined administrator role, such as instance Administrator, you already have the permissions needed to work with scripts and no further configuration is required.\
> If you use a custom role, an administrator must grant the following RBAC permissions. Some permissions depend on others, so set them in this order:
>
> **Note:** 1. **Scripts** (**Investigation & Response** → **Automations**): Set to **Enabled**. You can't enable **Playbooks** until **Scripts** is enabled. Role-level permissions determine your ability to create new scripts or edit those marked as **Public**. For detailed information on the access model, see [Access to scripts](scripts/access-to-scripts.md).
> 2. **Playbooks** (**Investigation & Response** → **Automations**): Set to **Enabled**.
> **Note:** 3. **Cases and Issues** (**Cases & Issues**): Set to **View** or **View/Edit**. You need this to view the results of scripts executed within an investigation.
>
> **Note:** If your scripts use secrets from the credential store, your user role needs at least **View** permission for **Credentials**. If it is set to **None**:
>
> **Note:** * Calls that retrieve a secret, such as Python SDK commands or their JavaScript equivalents, return an unauthorized error or an empty result.
> * You can't select or reference stored credentials when you test scripts in the Playground.
>
> **Note:** To remove script access from a role completely, change the permissions in this order:
>
> **Note:** 1. Set **Playbooks** to **Disabled**.
> 2. Set **Playground** to **None**.
> **Note:** 3. Set **Scripts** to **Disabled**.
>
> **Note:** For more information about script permissions, see [Script permissions](../../reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/automation-permissions/script-permissions.md).

### **Automation Engineer agent**

Use the AI-powered Automation Engineer agent to simplify Python script creation and management through an intuitive, interactive experience. It enables you to generate, modify, and query automation scripts with the Cortex Agentic Assistant natural language chat prompt. For example, within the chat, you can ask the agent to explain the specific script currently open or pose general technical questions regarding script logic.

For more details about using the Automation Engineer agent, see [Accelerate script development using the Automation Engineer agent](scripts/accelerate-script-development-using-the-automation-engineer-agent.md).

> **Warning:** The Automation Engineer agent is available when the **Agentic Assistant** feature is enabled, for users with script editing permissions. For more information, see Cortex Agentic Assistant and [Cortex Agentic Assistant permissions](../../reference-and-developer-docs/role-based-access-control/cortex-agentic-assistant-permissions.md).
