---
description: >-
  Manage Cortex XSIAM playbook versions, test safely, and promote automation
  content between tenants.
tags:
  - cortex-xsiam
---

# Playbook versioning and promotion

### Version history

* **Playbooks:** Save a version with a description from the menu next to **Save Playbook**. Open **Version history for all Playbooks** to see the commit message, change type, date, and author, and **Restore** a previous version. See [Manage playbook content](../../configure-cortex-xsiam/automations/playbooks/build-your-playbook/manage-playbook-content).

{% hint style="info" %}
Autonomous playbooks are versioned and updated by Palo Alto Networks. You cannot edit, duplicate, or promote them.
{% endhint %}

* **Scripts:** The scripts page shows version history for recently modified or deleted scripts.
* **Audit log:** Creation, modification, and deletion of playbooks and rules are recorded in the management audit log.

### Test before production

Use the **Playground**, a non-production investigation that isn't connected to a live case, to run commands, scripts, and integrations safely. Playground access is controlled by Playground permissions. See [Playground permissions](../../reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/automation-permissions/playground-permissions).

{% hint style="info" %}
Test AI-generated content and new custom agents and actions in a development tenant.
{% endhint %}

### Move content between tenants

| Need                              | Method                                                                                                                                                                                                                                                                              |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| One-time copy                     | **Settings** → **Configurations** → **General** → **Server Settings** → **Custom Content**: export all custom content as a bundle, then upload it in the destination tenant. See [Configure server settings](../../onboard-cortex-xsiam/post-deployment/configure-server-settings). |
| Ongoing development-to-production | Connect a built-in or private Git **remote repository**. Push from the development tenant, and pull in production. See [Push and pull content](../../configure-cortex-xsiam/remote-repository-management/push-and-pull-content).                                                    |
| Reuse within a tenant             | Use sub-playbooks and custom content packs.                                                                                                                                                                                                                                         |

{% hint style="info" %}
Dashboards, lists, parsing rules, data model rules, and correlation rules aren't supported by remote repository push and pull. Export them separately. Avoid pushing between tenants that run different versions.
{% endhint %}
