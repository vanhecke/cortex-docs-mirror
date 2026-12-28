---
description: >-
  Review the Microsoft Azure permissions that Cortex Data Security requests for
  the Private Registry Role (azurePrivateRegistryRole-{suffix}) in the Registry
  Scan capability.
tags:
  - cortex-data-security
---

# Private Registry Role (azurePrivateRegistryRole-{suffix})

Custom Azure RBAC role granting permission to approve private endpoint connections to Azure Container Registry. Used to enable Cortex Data Security to reach customer registries that have public network access disabled.

|                  |                                                                                                                                       |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Created when     | Both private registry connection and registry scanning are active.                                                                    |
| Assigned to      | Cortex Data Security Service Principal.                                                                                               |
| Assignment scope | Subscription.                                                                                                                         |
| Used by          | Cortex Data Security, to approve private endpoint connections so it can pull images from registries that have public access disabled. |

**`azurePrivateRegistryRole-{suffix}` permissions:**

| Permission                                                                       | Description                                                                                                                                                                                                              |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Microsoft.ContainerRegistry/registries/PrivateEndpointConnectionsApproval/action | Approve private endpoint connections to container registries. Cortex Data Security uses this permission to enable private connectivity for registry scanning, invoked only when a security policy violation is detected. |
