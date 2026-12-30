# Scripts

Path: Cortex XDR Documentation > Detect, investigate, and respond to threats > Investigate and respond to cases > Automation > Scripts
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/scripts
Products: cortex-xdr
Summary: Create and manage scripts for automated workflows.
On the Scripts page, you can view, edit, and create scripts in JavaScript, Python, or PowerShell. When creating a script, you can access all Cortex XDR APIs, including access to issues and investigations, and share data with the War Room. Scripts can receive and access arguments and can be password-protected.

> **Note:** **Prerequisite**
>
> **Note:** To work with scripts, an administrator must configure your user role with specific RBAC permissions.
>
> **Note:** * Permissions must be enabled in the following order:
>
> **Note:** 1. **Scripts**: This component (under **Investigation & Response** → **Automations**) must be set to **Enabled** first. It is the foundational permission for all automation; if **Scripts** are not enabled, you cannot configure **Playbooks** or **Cases and Issues**. Role-level permissions determine your ability to create new scripts or edit those marked as **Public**. For detailed information on the access model, see [Access to scripts](../../../reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/automation-permissions-1/script-permissions.md).
> 2. **Playbooks**: Once **Scripts** are enabled, you can set **Playbooks** (under **Investigation & Response** → **Automations**) to **Enabled**.
> **Note:** 3. **Cases and Issues**: Finally, you can set **Cases and Issues** (under **Cases & Issues**) to **View** or **View/Edit**. This is required to view the results of scripts executed within an investigation.
>
> **Note:** * **Credentials**: To develop or execute scripts that interact with external services via stored secrets, your user role must have a minimum of **View** permissions for **Credentials**. If set to **None**, the system blocks scripts from fetching authentication data from the credential store.
> * **Execution failure**: Any Python SDK command or JavaScript equivalent used to retrieve a secret will return an unauthorized error or an empty result during execution.
> **Note:** * **Development impact**: You will be unable to select or reference stored credentials when testing scripts in the Playground if your role is restricted.
> * **Restricting script access:** To completely restrict script access, first set the RBAC permissions for **Playbooks** to **Disabled** and **Playground** to **None**, and then set the **Scripts** permission to **Disabled**.

**Automation Engineer agent**

Use the AI-powered Automation Engineer agent to simplify Python script creation and management through an intuitive, interactive experience. It enables you to generate, modify, and query automation scripts with the Cortex Agentic Assistant natural language chat prompt. For example, within the chat, you can ask the agent to explain the specific script currently open or pose general technical questions regarding script logic and the AgentiX SDK.

For more details about using the Automation Engineer agent, see [Accelerate script development using the Automation Engineer agent](scripts/accelerate-script-development-using-the-automation-engineer-agent.md).
