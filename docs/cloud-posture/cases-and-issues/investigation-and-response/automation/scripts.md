# Scripts

Path: Cortex Cloud Posture Management > Cases and issues > Investigation and response > Automation > Scripts
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/scripts
Products: cortex-cloud-posture, cortex-cloud
Summary: Create, manage, and run scripts in Cortex Cloud.
Automation scripts are individual code entities used to perform specific actions within a playbook or as standalone commands in the CLI. On the **Scripts** page (Investigation & Response → **Automation** → **Scripts**), you can view, edit, and create scripts in JavaScript, Python, or PowerShell.

When creating a script, you can access all APIs, including cases and investigations, and share data in the War Room. Scripts can receive and access arguments and can be password-protected.

> **Note:** ### Prerequisite
>
> **Note:** To work with scripts, an administrator must configure your user role with specific RBAC permissions.
>
> **Note:** Permissions must be enabled in the following order:
>
> **Note:** 1. **Scripts**: This component (under **Investigation & Response** → **Automations**) must be set to **Enabled** first. It is the foundational permission for all automation; if **Scripts** are not enabled, you cannot configure **Playbooks** or **Cases and Issues**. Role-level permissions determine your ability to create new scripts or edit those marked as **Public**. For detailed information on the access model, see [Access to scripts](scripts/access-to-scripts.md).
> 2. **Playbooks**: Once **Scripts** are enabled, you can set **Playbooks** (under **Investigation & Response** → **Automations**) to **Enabled**.
> **Note:** 3. **Cases and Issues**: Finally, you can set **Cases and Issues** (under **Cases & Issues**) to **View** or **View/Edit**. This is required to view the results of scripts executed within an investigation.
>
> **Note:** * **Credentials**: To develop or execute scripts that interact with external services via stored secrets, your user role must have a minimum of **View** permissions for **Credentials**. If set to **None**, the system blocks scripts from fetching authentication data from the credential store.
> * **Execution failure**: Any Python SDK command or JavaScript equivalent used to retrieve a secret will return an unauthorized error or an empty result during execution.
> **Note:** * **Development impact**: You will be unable to select or reference stored credentials when testing scripts in the Playground if your role is restricted.
> * **Restricting script access:** To completely restrict script access, first set the RBAC permissions for **Playbooks** to **Disabled** and **Playground** to **None**, and then set the **Scripts** permission to **Disabled**.

### Automation Engineer agent

Use the AI-powered Automation Engineer agent to simplify Python script creation and management through an intuitive, interactive experience. It enables you to generate, modify, and query automation scripts with the Cortex Agentic Assistant natural language chat prompt. For example, within the chat, you can ask the agent to explain the specific script currently open or pose general technical questions regarding script logic and the AgentiX SDK.

For more details about using the Automation Engineer agent, see [Accelerate script development using the Automation Engineer agent](scripts/accelerate-script-development-using-the-automation-engineer-agent.md).

> **Warning:** The Automation Engineer agent is available when the **Agentic Assistant** feature is enabled, for users with script editing permissions. For more information, see [Cortex Agentic Assistant](../../../get-started/agentic-ai-in-cortex-cloud.md) and [Agentic Assistant role-based access control](../../../onboard-and-configure/post-deployment-steps/configure-the-cortex-agentic-assistant/agentic-assistant-role-based-access-control.md).
