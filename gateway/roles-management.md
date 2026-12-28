---
description: Configure roles in the Cortex tenant or Cortex Gateway.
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

# Roles management

You can assign the following permissions to various components in Cortex:

| Permission | Description                                 |
| ---------- | ------------------------------------------- |
| None       | No access to the specified component.       |
| View       | View, but not edit the specified component. |
| View/Edit  | View and edit the specified component.      |

#### Next steps

Create roles or customize existing roles (recommended) in Cortex Gateway or the Cortex tenant.

Before you start creating or customizing roles, do the following:

* Review the [Predefined roles in Cortex Gateway](roles-management/predefined-roles-in-cortex-gateway) topic.
*   Decide where you want to create roles (Cortex Gateway, the tenant, or both).

    Any roles and user groups created in Cortex Gateway are available for all tenants. In the Cortex tenant, all roles created in the tenant are specific to the tenant. Advanced settings such as default dashboards/queries and shifts can only be defined at the tenant level. Only user groups created on the tenant can be mapped to SAML groups when using SAML SSO.
* Decide whether you want to assign roles to users directly or through membership in user groups (recommended) in Cortex Gateway or the Cortex tenant.
