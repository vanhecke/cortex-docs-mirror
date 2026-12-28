---
description: >-
  Learn how Cortex AgentiX versions, tests, and promotes playbooks and custom
  content across development and production tenants.
tags:
  - cortex-agentix
---

# Playbook versioning and promotion

### Version history

* **Playbooks:** Save a version with a description from the menu next to **Save Playbook**. Open **Version history for all Playbooks** to see the commit message, change type, date, and author, and **Restore** a previous version. See [Manage playbook content](../../configure-cortex-agentix/automations/playbooks/build-your-playbook/manage-playbook-content).
* **Scripts:** The scripts page shows version history for recently modified or deleted scripts.
* **Audit log:** Creation, modification, and deletion of playbooks and rules are recorded in the management audit log.

### Test before production

Use the **Playground**, a non-production investigation that isn't connected to a live case, to run commands, scripts, and integrations safely. Access is controlled by the **Playground** permission. See [Playground permissions](../../configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/investigation-and-response-permissions/playground-permissions).

{% hint style="info" %}
Test AI-generated content and new custom agents and actions in a development tenant.
{% endhint %}

### Move content between tenants

| Need                              | Method                                                                                                                                                                                                                                                                                      |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| One-time copy                     | **Settings** → **Configurations** → **General** → **Server Settings** → **Custom Content**: export all custom content as a bundle, then upload it in the destination tenant. See [Configure server settings](../../onboard-cortex-agentix/post-deployment-steps/configure-server-settings). |
| Ongoing development-to-production | Connect a built-in or private Git **remote repository**. Push from the development tenant, and pull in production. See [Push and pull content](../../configure-cortex-agentix/remote-repository-management/push-and-pull-content).                                                          |
| Reuse within a tenant             | Use sub-playbooks and custom content packs.                                                                                                                                                                                                                                                 |

{% hint style="info" %}
Dashboards, lists, parsing rules, data model rules, and correlation rules aren't supported by remote repository push and pull. Export them separately. Avoid pushing between tenants that run different versions.
{% endhint %}
