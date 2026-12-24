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
