---
description: >-
  Set up and configure roles and user groups for the Cortex AgentiX tenant and
  Cortex Gateway. Configure authentication and manage users.
tags:
  - cortex-agentix
---

# Users, groups, and roles in Cortex AgentiX

Cortex uses role-based access control (RBAC) to manage roles with specific permissions for controlling user access. RBAC helps manage access to components, so that users, based on their roles, are granted the minimal access required to accomplish their tasks.

You can create or configure roles, users, and user groups in Cortex Gateway, the tenant, or both. For example, create a **Manager** role in Cortex Gateway, which enables you to maintain the Manager role in a central place with the same level of access for all tenants. If you are using SSO, you create a user group in the Cortex tenant that includes the **Manager** role, assign tenant users to this group, and map the user group to your SAML group.

Cortex Gateway and the tenant have different options and requirements.

| **Location**   | **Details**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cortex Gateway | <p>A centralized portal for managing roles, user groups, and users for all tenants. Any roles and user groups created in Cortex Gateway are available for all tenants.</p><p>Only users with the Account Admin role can manage roles, tenants, and user groups in Cortex Gateway.</p><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>To make users visible in the <strong>Users</strong> list within the Cortex tenant, an administrator must first assign them the <strong>Cortex User</strong> role in the Customer Support Portal (CSP). For more information, see <a href="user-management/manage-users-in-the-cortex-agentix-tenant">Manage users in the Cortex AgentiX tenant</a>.</p></div> |
| Cortex tenant  | <p>(Recommended) All permissions and roles are specific to the tenant and exist only at the tenant level. Advanced settings such as default dashboards, queries, and shift management can only be defined per role at the tenant level. Only user groups created on the tenant can be mapped to SAML groups when using SAML SSO.</p><p>You need the Account Admin or Instance Administrator role to manage roles, users, and user groups.</p>                                                                                                                                                                                                                                                                                                                        |

### Roles

Roles enable you to define permissions for specific components, such as cases and issues, playbooks, scripts, and jobs. For example, you can create a role that allows users to edit cases and issues, but not edit playbooks. You can create new roles or customize out-of-the-box roles.

Roles can also be used to define permissions for integration commands. On the **Integration Permissions** page, you can assign roles to specific integration instances (all commands for that instance) or specific integration instance commands. For example, you could assign the **Generic Export Indicators Service** integration instance the Account Admin role, or you could restrict certain commands in the **Core Rest API** to a specific role. For more information, see [Integration Permissions](../cortex-agentix-data-sources-and-connectors/administration-and-troubleshooting/integrations/configure-integration-permissions).

### User groups

While roles can be assigned directly to users, we recommend creating user groups. Each user group has a single role associated with it, but each user group can contain multiple users, and user groups can be nested within each other, enabling you to further refine your RBAC requirements. Users can belong to several user groups.

### Nested roles

Cortex AgentiX uses group nesting, where the group with higher permissions includes the permissions of the group with lower permissions, but as a subset of the group with lower permissions. For example, the Admin user group is included as a subset of the Analyst user group, as shown in the following graphic. The Admin role includes the permissions of the Analyst role.

![nested-roles.png](https://404732257-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FocwvgxtzkvBHMLbPsZuG%2Fuploads%2Fgit-blob-afb289dd8d615642bf84b8bda91e0af429b9bee2%2Fa54e0d974ee6bd0d54ad548606ffdb2c431500a78bb0bf167585ee6c90568495.png?alt=media)

For example, Content Developer and Analyst user groups include Employee user group permissions and are nested in the Employee user group.

### Dataset access permissions

Configuring dataset access depends on the type of dataset:

* **System-managed datasets**: (Raw, System, Snapshot, and External) Access is managed by RBAC permissions on the **Datasets** tab. For new roles, **Enable dataset access management** is disabled by default, providing access to all system-managed datasets. When enabled, you can restrict access to specific dataset categories and individual datasets.
* **User-managed datasets**: (User, Lookup, Dataset Views, and Correlation) Access is managed per object via the **Share** action in the **Dataset Management** page. This ensures that users only interact with datasets they own, that have been shared with them, or that are marked as **Public**.

For more information on how to set dataset access permissions, see Manage access to datasets.

{% hint style="info" %}
### Note

You can only set dataset access permission for a user role in the tenant. These settings are disabled in Cortex Gateway
{% endhint %}

### Scope-Based Access Control (SBAC)

SBAC enables you to assign users to specific tags of different types in your organization. By default, all users have management access to all tags in the tenant. However, after an administrator assigns a management scope to a user (non-administrator), the user is then able to manage only the specific tags and their associated entities that are predefined within that scope. For more information, see

### **Per-object access management**

In addition to role-level permissions, Cortex Cloud enforces least-privileged access for individual instances of custom (user-defined) objects. Supported objects include:

* Dashboards and widgets
* Report Templates
* Playbooks and Scripts
* Saved XQL queries (located in the Query Library)
* User-managed datasets (User, Lookup, Dataset Views, and Correlation datasets)

For more information, see [Manage access to objects](manage-access-to-objects).

### Authentication

You can create users in the Customer Support Portal or by using SAML Single Sign-On (SSO) in the tenant. After you create users, they authenticate by doing the following:

* Authenticate through the Customer Support Portal
* Authenticate by using SAML Single Sign-On (SSO) in the Cortex tenant

### Manage users

By default, users do not have roles assigned and do not automatically have access to tenant data until you assign them a role or add them as members of a user group that has an assigned role.
