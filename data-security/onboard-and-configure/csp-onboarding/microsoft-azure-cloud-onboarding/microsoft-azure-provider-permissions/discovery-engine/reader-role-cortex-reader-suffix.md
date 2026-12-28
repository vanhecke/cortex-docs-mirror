---
description: >-
  Review the Microsoft Azure permissions that Cortex Data Security requests for
  the Reader Role (cortex-reader-{suffix}) in the Discovery Engine capability.
tags:
  - cortex-data-security
---

# Reader Role (cortex-reader-{suffix})

This custom Azure RBAC role grants read-only access to Azure resource metadata via the `*/read` action. No resource is ever created, modified, or deleted.

|                  |                                                                                                                   |
| ---------------- | ----------------------------------------------------------------------------------------------------------------- |
| Created when     | All onboarding scopes.                                                                                            |
| Assigned to      | Cortex Data Security Service Principal.                                                                           |
| Assignment scope | Matches the onboarded scope.                                                                                      |
| Used by          | Cortex Data Security asset discovery to read metadata across the Azure resource types Cortex Data Security scans. |

**`cortex-reader-{suffix}` permissions:**

| Permission | Description                                                                                                                                                                                                                     |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| \*/read    | Provide read-only access to get metadata of all managed data assets. Cortex Data Security uses this broad read permission to inventory and assess the security posture of all Azure resources without making any modifications. |
