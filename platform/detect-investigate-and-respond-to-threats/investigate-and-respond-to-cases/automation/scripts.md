# Scripts
> Create and manage scripts for automated workflows.
Applies to: XDR CLOUD-PM CLOUD-RT
Other versions: XSIAM AGENTIX `../../../configure-cortex-xsiam/automations/scripts.md`
src: cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/scripts, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/scripts, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/scripts

[only XDR CLOUD-RT]

On the Scripts page, you can view, edit, and create scripts in JavaScript, Python, or PowerShell. When creating a script, you can access all Cortex APIs, including access to issues and investigations, and share data with the War Room. Scripts can receive and access arguments and can be password-protected.

[/only]

[only CLOUD-PM]

Automation scripts are individual code entities used to perform specific actions within a playbook or as standalone commands in the CLI. On the **Scripts** page (Investigation & Response → **Automation** → **Scripts**), you can view, edit, and create scripts in JavaScript, Python, or PowerShell.

When creating a script, you can access all APIs, including cases and investigations, and share data in the War Room. Scripts can receive and access arguments and can be password-protected.

[/only]

[only XDR CLOUD-PM]

**Note:**
**Prerequisite**

To work with scripts, an administrator must configure your user role with specific RBAC permissions.

[/only]

[only CLOUD-RT]

**Note:**
**Prerequisite**\
To work with scripts, an administrator must configure your user role with specific RBAC permissions.

[/only]

* Permissions must be enabled in the following order:

[only XDR CLOUD-PM]

1. **Scripts**: This component (under **Investigation & Response** → **Automations**) must be set to **Enabled** first. It is the foundational permission for all automation; if **Scripts** are not enabled, you cannot configure **Playbooks** or **Cases and Issues**. Role-level permissions determine your ability to create new scripts or edit those marked as **Public**. For detailed information on the access model, see [Access to scripts](../../../reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/automation-permissions-1/script-permissions.md).
2. **Playbooks**: Once **Scripts** are enabled, you can set **Playbooks** (under **Investigation & Response** → **Automations**) to **Enabled**.
3. **Cases and Issues**: Finally, you can set **Cases and Issues** (under **Cases & Issues**) to **View** or **View/Edit**. This is required to view the results of scripts executed within an investigation.

[/only]

[only CLOUD-RT]

1. **Scripts**: This component (under **Investigation & Response** → **Automations**) must be set to **Enabled** first. It is the foundational permission for all automation; if **Scripts** are not enabled, you cannot configure **Playbooks** or **Cases and Issues**. Role-level permissions determine your ability to create new scripts or edit those marked as **Public**. For detailed information on the access model, see Access to scripts.
2. **Playbooks**: Once **Scripts** are enabled, you can set **Playbooks** (under **Investigation & Response** → **Automations**) to **Enabled**.
3. **Cases and Issues**: Finally, you can set **Cases and Issues** (under **Cases & Issues**) to **View** or **View/Edit**. This is required to view the results of scripts executed within an investigation.

[/only]

* **Credentials**: To develop or execute scripts that interact with external services via stored secrets, your user role must have a minimum of **View** permissions for **Credentials**. If set to **None**, the system blocks scripts from fetching authentication data from the credential store.
  * **Execution failure**: Any Python SDK command or JavaScript equivalent used to retrieve a secret will return an unauthorized error or an empty result during execution.
  * **Development impact**: You will be unable to select or reference stored credentials when testing scripts in the Playground if your role is restricted.
* **Restricting script access:** To completely restrict script access, first set the RBAC permissions for **Playbooks** to **Disabled** and **Playground** to **None**, and then set the **Scripts** permission to **Disabled**.

**Automation Engineer agent**

Use the AI-powered Automation Engineer agent to simplify Python script creation and management through an intuitive, interactive experience. It enables you to generate, modify, and query automation scripts with the Cortex Agentic Assistant natural language chat prompt. For example, within the chat, you can ask the agent to explain the specific script currently open or pose general technical questions regarding script logic and the Cortex SDK.

For more details about using the Automation Engineer agent, see [Accelerate script development using the Automation Engineer agent](../../../configure-cortex-xsiam/automations/scripts/accelerate-script-development-using-the-automation-engineer-agent.md).

[only CLOUD-PM]

**Warning:**
The Automation Engineer agent is available when the **Agentic Assistant** feature is enabled, for users with script editing permissions. For more information, see [Cortex Agentic Assistant](../../../get-started/agentic-ai-in-cortex-cloud.md) and [Agentic Assistant role-based access control](../../../onboard-and-configure/post-deployment-steps/configure-the-cortex-agentic-assistant/agentic-assistant-role-based-access-control.md).

[/only]
