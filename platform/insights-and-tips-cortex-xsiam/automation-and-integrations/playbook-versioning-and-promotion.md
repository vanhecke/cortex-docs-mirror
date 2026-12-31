# Playbook versioning and promotion
> Manage Cortex playbook versions, test safely, and promote automation content between tenants.
Applies to: XSIAM AGENTIX
src: cortex-xsiam/insights-and-tips-cortex-xsiam/automation-and-integrations/playbook-versioning-and-promotion, cortex-agentix/insights-and-tips-cortex-agentix/automation-and-integrations/playbook-versioning-and-promotion

### Version history

[only XSIAM]

* **Playbooks:** Save a version with a description from the menu next to **Save Playbook**. Open **Version history for all Playbooks** to see the commit message, change type, date, and author, and **Restore** a previous version. See [Manage playbook content](../../configure-cortex-xsiam/automations/playbooks/build-your-playbook/manage-playbook-content.md).

**Note:**
Autonomous playbooks are versioned and updated by Palo Alto Networks. You cannot edit, duplicate, or promote them.

* **Scripts:** The scripts page shows version history for recently modified or deleted scripts.
* **Audit log:** Creation, modification, and deletion of playbooks and rules are recorded in the management audit log.

[/only]

[only AGENTIX]

* **Playbooks:** Save a version with a description from the menu next to **Save Playbook**. Open **Version history for all Playbooks** to see the commit message, change type, date, and author, and **Restore** a previous version. See [Manage playbook content](../../configure-cortex-xsiam/automations/playbooks/build-your-playbook/manage-playbook-content.md).
* **Scripts:** The scripts page shows version history for recently modified or deleted scripts.
* **Audit log:** Creation, modification, and deletion of playbooks and rules are recorded in the management audit log.

[/only]

### Test before production

[only XSIAM]

Use the **Playground**, a non-production investigation that isn't connected to a live case, to run commands, scripts, and integrations safely. Playground access is controlled by Playground permissions. See [Playground permissions](../../reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/automation-permissions/playground-permissions.md).

[/only]

[only AGENTIX]

Use the **Playground**, a non-production investigation that isn't connected to a live case, to run commands, scripts, and integrations safely. Access is controlled by the **Playground** permission. See [Playground permissions](../../reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/automation-permissions/playground-permissions.md).

[/only]

**Note:**
Test AI-generated content and new custom agents and actions in a development tenant.

### Move content between tenants

| Need | Method |
|---|---|
| One-time copy | **Settings** → **Configurations** → **General** → **Server Settings** → **Custom Content**: export all custom content as a bundle, then upload it in the destination tenant. See [Configure server settings](../../onboard-cortex-xsiam/post-deployment/configure-server-settings.md). |
| Ongoing development-to-production | Connect a built-in or private Git **remote repository**. Push from the development tenant, and pull in production. See [Push and pull content](../../configure-cortex-xsiam/remote-repository-management/push-and-pull-content.md). |
| Reuse within a tenant | Use sub-playbooks and custom content packs. |

**Note:**
Dashboards, lists, parsing rules, data model rules, and correlation rules aren't supported by remote repository push and pull. Export them separately. Avoid pushing between tenants that run different versions.
