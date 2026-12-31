# Manage actions
> Manage actions that extend Cortex Agentic Assistant capabilities.
Applies to: XSIAM CLOUD-PM CLOUD-RT AGENTIX
Other versions: XDR `../../../configure-cortex-xdr/configure-and-deploy-cortex-xdr/configure-the-cortex-agentic-assistant/agents-hub/manage-actions.md`; XDR `../../../onboard-cortex-xdr/post-deployment-steps/configure-the-cortex-agentic-assistant/agents-hub/manage-actions.md`
src: cortex-xsiam/configure-cortex-xsiam/configure-the-cortex-agentic-assistant-1/agents-hub/manage-actions, cortex-cloud-posture-management/onboard-and-configure/post-deployment-steps/configure-the-cortex-agentic-assistant/agents-hub/manage-actions, cortex-cloud-runtime-security/onboard-and-configure/post-deployment-steps/configure-the-cortex-agentic-assistant/agents-hub/manage-actions, cortex-agentix/configure-cortex-agentix/configure-the-cortex-agentic-assistant/agents-hub/manage-actions

Actions wrap diverse capabilities (such as playbooks, scripts, AI prompts, and commands) to make them accessible and executable by an agent. You can use out-of-the-box system actions or register new actions.

**Note:**
To manage actions in the Agentic Assistant Hub, you must have the correct permissions. For more information, see [Agentic Assistant role-based access control](../agentic-assistant-role-based-access-control.md).

There are two types of actions in the Agentic Assistant Hub:

*   **System actions**: Cortex contains more than 50 out-of-the-box system actions that can be disabled or enabled, but cannot be edited or deleted.

    To find and install additional content packs that include actions, go to **Marketplace** and select **Content pack includes** and **Actions**.

    System actions may rely on content packs that need to be installed and configured.

* **Custom actions**: Users can register existing or new scripts, commands, and AI prompts as actions. Custom actions can be edited, deleted, enabled, or disabled.

[only XSIAM CLOUD-PM CLOUD-RT]

Any action marked as sensitive to require user approval requires explicit user approval before execution. This is particularly crucial for operations that might alter system reality or affect an organization’s budget, such as isolating an endpoint or revoking user access. System actions are marked sensitive if they affect system reality. When creating custom actions, you decide which actions should be marked as sensitive for your organization.

The execution of system or custom actions that are based on integration commands can be restricted using [integration permissions](../../../reference-and-developer-docs/role-based-access-control/configuration-permissions/integrations-permissions.md).

[/only]

[only AGENTIX]

Any action marked as sensitive to require user approval requires explicit user approval before execution. This is particularly crucial for operations that might alter system reality or affect an organization’s budget, such as revoking user access. System actions are marked sensitive if they affect system reality. When creating custom actions, you decide which actions should be marked as sensitive for your organization.

The execution of system or custom actions that are based on integration commands can be restricted using [Configure integration permissions](../../cortex-xsiam-data-sources/administration-and-troubleshooting/integrations/configure-integration-permissions.md).

[/only]

**Manage existing actions**

[only XSIAM]

From the **Actions** tab of the **Agentic Assistant Hub**, click [icon: three dots] for an action to edit, delete, or disable an existing custom action. System actions can be enabled or disabled, and you can change them from sensitive to non-sensitive or from non-sensitive to sensitive.

[/only]

[only CLOUD-PM CLOUD-RT AGENTIX]

From the **Actions** tab of the **Agentic Assistant Hub**, click [icon: three dots] for an action to edit, delete, or disable an existing custom action. System actions can be enabled or disabled and you can change them from sensitive to non-sensitive or from non-sensitive to sensitive.

[/only]

**Search, filter, and sort actions**

You can use the dropdown filter to search all actions, custom actions, system actions, enabled actions, disabled actions, sensitive actions, or non-sensitive actions. You can also filter by source types: command, script, or playbook.

You can sort actions by creation time or update time.
