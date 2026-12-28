---
description: View, create, edit, and delete roles in Cortex Gateway.
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-xdr-3
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
  - cortex-data-security
  - cortex-xsoar-8-saas
  - cortex-xsoar-8-on-prem
  - cortex-xpanse
---

# Manage roles in Cortex Gateway

[Cortex Gateway](https://cortex-gateway.paloaltonetworks.com/accounts) is a centralized portal for managing tenants, users, roles, and user groups.

{% hint style="info" %}
### Note

You must have an Account Admin role to manage tenants, users, roles, and user groups in Cortex Gateway.
{% endhint %}

When you log into Cortex Gateway you can see the available tenants according to Cortex products, which you can manage according to your CSP account, including activation and licenses.

In the **Permission Management** page, in the **Roles** tab, you can manage roles created in Cortex Gateway or the tenant.

You can view, create, and edit roles and permissions that have been created in Cortex Gateway (**All Tenants**) or a tenant. If you create a new role, it applies to all tenants. For example, you may want a management role to have the same permissions across all tenants. To limit them to a specific tenant, create the role in the tenant.

When right-clicking a role, you can perform several actions, such as editing a role, saving it as a new role, and removing a role (deleting a role that is not assigned to a user).

### **Create a role in the Cortex Gateway**

The roles you create provide more granular access control. You can add as many new roles as you need and combine them with user groups. You can set permission levels for viewing pages, limit potential actions, limit job actions, and limit scripts.

{% hint style="info" %}
You must have an Account Admin role to create or edit a role.

For Cortex XSOAR, you cannot define advanced settings such as managing shifts or setting default dashboards in Cortex Gateway, as these are exclusive to the Cortex XSOAR tenant.

We recommend copying and modifying out-of-the-box roles.
{% endhint %}

1. In Cortex Gateway, go to **Permission Management** → **Roles** → **New Role**.
2. Add the **Role name** and a meaningful **Description**.
3.  In the **Components** tab, define the role-based permissions and save the role.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>In Cortex XDR/XSIAM/AgentiX, the <strong>Datasets</strong> tab is disabled in the Cortex Gateway as you can only set dataset access permissions in Cortex XDR/XSIAM <strong>Access Management</strong>.</p><p>For more information, see the following:</p><p>Cortex XSIAM: <a href="https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-user-roles">Manage user roles</a></p><p>Cortex XDR: <a href="https://app.gitbook.com/s/FOhYBYLdbwpnbJgr6uaX/cortex-xdr-3.x-documentation/onboard-and-configure-cortex-xdr/post-deployment-steps/manage-user-roles-and-access-management/manage-user-roles">Manage user roles</a></p><p>Cortex AgentiX: <a href="https://app.gitbook.com/s/ocwvgxtzkvBHMLbPsZuG/configure-cortex-agentix/users-and-roles-management/roles-management/manage-roles-in-the-cortex-agentix-tenant">Manage user roles</a></p></div>
4. You can create user groups and add roles to them (recommended), assign roles directly to users after they have been added, or both.
