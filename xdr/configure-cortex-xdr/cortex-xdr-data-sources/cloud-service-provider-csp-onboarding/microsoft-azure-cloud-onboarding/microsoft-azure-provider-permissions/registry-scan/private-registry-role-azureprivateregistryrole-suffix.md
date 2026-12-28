---
description: >-
  Review the Microsoft Azure permissions that Cortex XDR requests for the
  Private Registry Role (azurePrivateRegistryRole-{suffix}) in the Registry Scan
  capability.
tags:
  - cortex-xdr
---

# Private Registry Role (azurePrivateRegistryRole-{suffix})

Custom Azure RBAC role granting permission to approve private endpoint connections to Azure Container Registry. Used to enable Cortex XDR to reach customer registries that have public network access disabled.

|                  |                                                                                                                             |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Created when     | Both private registry connection and registry scanning are active.                                                          |
| Assigned to      | Cortex XDR Service Principal.                                                                                               |
| Assignment scope | Subscription.                                                                                                               |
| Used by          | Cortex XDR, to approve private endpoint connections so it can pull images from registries that have public access disabled. |

**`azurePrivateRegistryRole-{suffix}` permissions:**

| Permission                                                                       | Description                                                                                                                                                                                                    |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Microsoft.ContainerRegistry/registries/PrivateEndpointConnectionsApproval/action | Approve private endpoint connections to container registries. Cortex XDR uses this permission to enable private connectivity for registry scanning, invoked only when a security policy violation is detected. |
