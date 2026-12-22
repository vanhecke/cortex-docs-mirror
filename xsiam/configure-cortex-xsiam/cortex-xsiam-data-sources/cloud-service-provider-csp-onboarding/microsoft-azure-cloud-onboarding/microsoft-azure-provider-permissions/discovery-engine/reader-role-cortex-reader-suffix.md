---
description: >-
  Review the Microsoft Azure permissions that Cortex XSIAM requests for the
  Reader Role (cortex-reader-{suffix}) in the Discovery Engine capability.
tags:
  - cortex-xsiam
---

# Reader Role (cortex-reader-{suffix})

This custom Azure RBAC role grants read-only access to Azure resource metadata via the `*/read` action. No resource is ever created, modified, or deleted.

|                  |                                                                                                   |
| ---------------- | ------------------------------------------------------------------------------------------------- |
| Created when     | All onboarding scopes.                                                                            |
| Assigned to      | Cortex XSIAM Service Principal.                                                                   |
| Assignment scope | Matches the onboarded scope.                                                                      |
| Used by          | Cortex XSIAM asset discovery to read metadata across the Azure resource types Cortex XSIAM scans. |

**`cortex-reader-{suffix}` permissions:**

| Permission | Description                                                                                                                                                                                                             |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| \*/read    | Provide read-only access to get metadata of all managed data assets. Cortex XSIAM uses this broad read permission to inventory and assess the security posture of all Azure resources without making any modifications. |

**Microsoft Graph Application (GRAPH\_API)**

Cortex XSIAM cloud infrastructure entitlement management (CIEM) and Entra ID posture assessment use these permissions to read the customer's Entra ID directory, such as users, groups, service principals, role assignments, and conditional access policies, to map who has access to the tenant and how that access is configured. This identity-plane data lives in Entra ID and is reachable only through Microsoft Graph. These permissions are only assigned on Tenant onboarding scope or Entra-only onboarding scope.

| Permission                            | Description                                                                                                                                                                                                                                                                                                                                            |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Application.Read.All                  | Read application registrations, service principals, and their app-role assignments from Microsoft Entra ID. Cortex XSIAM uses this permission to obtain the application-identity surface that discovery and CIEM need to build the identity graph.                                                                                                     |
| AuditLog.Read.All                     | Read audit log entries from Microsoft Entra ID. Cortex XSIAM uses this permission to monitor directory changes and assess identity security posture.                                                                                                                                                                                                   |
| Directory.Read.All                    | Read directory data including users, groups, and applications from Microsoft Entra ID. Cortex XSIAM uses this permission to inventory directory objects and assess identity security configurations.                                                                                                                                                   |
| Domain.Read.All                       | Read all domain properties in Entra ID. Cortex XSIAM uses this to assess domain configurations as part of identity security posture management.                                                                                                                                                                                                        |
| EntitlementManagement.Read.All        | Read access packages and entitlement management configurations from Microsoft Entra ID. Cortex XSIAM uses this permission to assess identity governance policies and access lifecycle management.                                                                                                                                                      |
| GroupMember.Read.All                  | Read group membership details from Microsoft Entra ID. Cortex XSIAM uses this permission to evaluate group membership configurations for identity security assessment.                                                                                                                                                                                 |
| Group.Read.All                        | Read group properties and memberships from Microsoft Entra ID. Cortex XSIAM uses this permission to inventory security groups and assess group-based access control configurations.                                                                                                                                                                    |
| IdentityProvider.Read.All             | Read identity provider configurations in Entra ID. Cortex XSIAM uses this to assess federated identity provider settings as part of identity security posture management.                                                                                                                                                                              |
| Organization.Read.All                 | Read organization properties and settings from Microsoft Entra ID. Cortex XSIAM uses this permission to assess tenant-level security configurations and organizational policies.                                                                                                                                                                       |
| Policy.Read.All                       | Read organization policies including conditional access from Microsoft Entra ID. Cortex XSIAM uses this permission to evaluate conditional access, authentication, and authorization policies.                                                                                                                                                         |
| Policy.Read.AuthenticationMethod      | Read authentication method policies in Entra ID. Cortex XSIAM uses this to assess the authentication methods policy configuration for security posture evaluation.                                                                                                                                                                                     |
| RoleAssignmentSchedule.Read.Directory | Read role assignment schedules in Entra ID. Cortex XSIAM uses this to inventory Privileged Identity Management (PIM) role assignments and assess privileged access configurations as part of identity security posture management.This permission is supported in commercial cloud environments only and is not available in government cloud regions. |
| RoleManagement.Read.All               | Read role definitions and role assignments from Microsoft Entra ID. Cortex XSIAM uses this permission to assess privileged access configurations and role-based access control posture.                                                                                                                                                                |
| User.Read.All                         | Read user profiles and properties from Microsoft Entra ID. Cortex XSIAM uses this permission to inventory user accounts and assess identity security configurations.                                                                                                                                                                                   |
