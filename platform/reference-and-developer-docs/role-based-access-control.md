# Role-Based Access Control
> Learn how Cortex role-based access control works, and find the predefined user roles and the permissions for each component.
Applies to: XSIAM XDR
src: cortex-xsiam/reference-and-developer-docs/role-based-access-control, cortex-xdr/reference-and-developer-docs/role-based-access-control

Cortex uses role-based access control (RBAC) to manage roles with specific permissions for controlling user access. Each role defines which components a user can view or edit, and which Cortex Query Language (XQL) datasets the user can query. Assign a predefined role, or create a custom role that grants only the permissions that a user needs.

To view and manage roles in the tenant, go to **Settings** → **Configurations** → **Access Management** → **Roles**. To set up users and assign roles to them, see [Set up users, groups, and roles](../onboard-cortex-xsiam/deployment-steps/set-up-users-and-roles.md).

## Predefined user roles

Cortex provides predefined roles with set permissions. You can't edit a predefined role, but you can copy it and customize the copy. We recommend copying a predefined role instead of creating a role from scratch, so that you don't miss permissions that other permissions depend on.

To help you decide which role to assign, the following list gives examples of predefined roles for different types of work:

* **Super user and administrative roles:** Instance Administrator, Deployment Admin, and IT Admin
* **Security and investigation roles:** Investigator, Responder, Security Admin, and Viewer
* **Specialized domain roles:** AppSec Admin, Compliance Administrator, and Data Security Viewer
* **Service account roles:** Generic Collector and CLI Role, which are for machine-to-machine authentication

For a description of every role, see [Predefined user roles](../onboard-cortex-xsiam/deployment-steps/set-up-users-and-roles.md).

## Role permissions by component

When you create or customize a role, you set permissions for each component. For example role personas, best practices, and dataset access options, see [Role permissions by component](role-based-access-control/role-permissions-by-component.md).

The following table lists the permission categories and what each one covers.

[only XSIAM]

| Permission category | What it covers |
|---|---|
| [Core tenant and administrative permissions](role-based-access-control/core-tenant-and-administrative-permissions.md) | System settings, user access, and platform setup. Includes [Configuration](role-based-access-control/configuration-permissions.md), [Marketplace](role-based-access-control/marketplace-permissions.md), and [Help](role-based-access-control/help-permissions.md) permissions. |
| [SOC Operations, Investigation & Response permissions](role-based-access-control/soc-operations-investigation-and-response-permissions.md) | Daily tools for triage, investigation, and response. Includes [Dashboards and Reports](role-based-access-control/dashboards-and-reports-permissions.md), [Cases and Issues](role-based-access-control/cases-and-issues-permissions.md), [Investigation and Response](role-based-access-control/investigation-and-response-permissions.md), [Jupyter and Observability apps](role-based-access-control/jupyter-and-observability-apps-permissions.md), [Threat Management](role-based-access-control/threat-management-permissions.md), [Exceptions Configuration](role-based-access-control/exceptions-configuration-permissions.md), [Managed Services](role-based-access-control/managed-services-permissions.md), and [Cortex Agentic Assistant](role-based-access-control/cortex-agentic-assistant-permissions.md) permissions. |
| [Agents and endpoint protection](role-based-access-control/agents-and-endpoint-protection.md) | Features that rely on the XDR agent. Includes [Inventory - Agent](role-based-access-control/inventory-agent-permissions.md) and [Data Security - Endpoint DLP](role-based-access-control/data-security-endpoint-dlp-permissions.md) permissions. |
| [Inventory - Assets permissions](role-based-access-control/inventory-assets-permissions~xsiam.md) | Asset inventory, asset groups, asset roles, network configuration, and legacy compliance. |
| [Exposure and Vulnerability Management permissions](role-based-access-control/exposure-and-vulnerability-management-permissions.md) | The vulnerability lifecycle, including attack surface, vulnerability management, and exposure management. |
| [Identity Security permissions](role-based-access-control/identity-security-permissions.md) | Cloud Identity Security, and Identity Threat Detection and Response (ITDR). |
| [Cloud Security and Posture Management permissions](role-based-access-control/cloud-security-and-posture-management-permissions~xsiam.md) | Cloud security features, including application security, cloud workload policies, cloud compliance, data security, and AI security. |

[/only]

[only XDR]

| Permission category | What it covers |
|---|---|
| [Core tenant and administrative permissions](role-based-access-control/core-tenant-and-administrative-permissions.md) | System settings, user access, and platform setup. Includes [Configuration](role-based-access-control/configuration-permissions.md), [Marketplace](role-based-access-control/marketplace-permissions.md), and [Help](role-based-access-control/help-permissions.md) permissions. |
| [SOC Operations, Investigation & Response permissions](role-based-access-control/soc-operations-investigation-and-response-permissions.md) | Daily tools for triage, investigation, and response. Includes [Dashboards and Reports](role-based-access-control/dashboards-and-reports-permissions.md), [Cases and Issues](role-based-access-control/cases-and-issues-permissions.md), [Investigation and Response](role-based-access-control/investigation-and-response-permissions.md), [Threat Management](role-based-access-control/threat-management-permissions.md), [Exceptions Configuration](role-based-access-control/exceptions-configuration-permissions.md), and [Cortex Agentic Assistant](role-based-access-control/cortex-agentic-assistant-permissions.md) permissions. |
| [Agents and endpoint protection](role-based-access-control/agents-and-endpoint-protection.md) | Features that rely on the XDR agent. Includes [Inventory - Agent](role-based-access-control/inventory-agent-permissions.md) and [Data Security - Endpoint DLP](role-based-access-control/data-security-endpoint-dlp-permissions.md) permissions. |
| [Inventory - Assets permissions](role-based-access-control/inventory-assets-permissions.md) | Asset inventory, asset groups, asset roles, network configuration, and legacy compliance. |
| [Attack Surface permissions](role-based-access-control/attack-surface-permissions.md) | Attack surface rules and vulnerability testing for external-facing assets. |
| [Vulnerability Management permissions](role-based-access-control/exposure-and-vulnerability-management-permissions/vulnerability-management-permissions.md) | Vulnerability issues, findings, CVEs, and vulnerability policies. |
| [Identity Security permissions](role-based-access-control/identity-security-permissions.md) | Cloud Identity Security, and Identity Threat Detection and Response (ITDR). |
| [Cloud Security and Posture Management permissions](role-based-access-control/cloud-security-and-posture-management-permissions.md) | Cloud security features, including application security, cloud workload policies, cloud compliance, data security, and AI security. |

[/only]
