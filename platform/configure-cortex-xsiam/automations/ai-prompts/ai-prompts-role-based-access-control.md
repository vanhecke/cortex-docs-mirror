# AI prompts role-based access control
> Manage Cortex AI prompt permissions using role-based access control.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/automations/ai-prompts/ai-prompts-role-based-access-control, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/ai-prompts/ai-prompts-role-based-access-control, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/ai-prompts/ai-prompts-role-based-access-control, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/ai-prompts/ai-prompts-role-based-access-control, cortex-agentix/configure-cortex-agentix/automations/ai-prompts/ai-prompts-role-based-access-control

[only XSIAM XDR CLOUD-PM CLOUD-RT]

Instance and Account admins have full control over the permissions and access that users have to AI prompts. Cortex uses role-based access control (RBAC) to manage access to the AI prompts library, as well as access to create, edit and delete prompts in the prompts library and in the playbook editor.

[/only]

[only AGENTIX]

Instance and Account admins have full control over the permissions and access that users have to AI prompts. Cortex AgentiX uses role-based access control (RBAC) to manage access to the AI prompts library, as well as access to create, edit, and delete prompts in the prompts library and in the playbook editor.

[/only]

By default, Instance and Account admins have full view/edit permissions enabled. When editing or creating other roles, in the **CORTEX AGENTIC ASSISTANT** section, you can enable **AI Prompts**. If you enable the feature for a role, the user can view prompts in the AI prompts library. In addition, after enabling **AI Prompts**, you can select the following:

| Permission | Description |
|---|---|
| Manage prompts library | When selected, the user role can create, edit, and delete prompts in the AI prompts library. |
| Manage prompts in playbook editor | When selected, the user role can create and edit AI prompts in the playbook editor. |
