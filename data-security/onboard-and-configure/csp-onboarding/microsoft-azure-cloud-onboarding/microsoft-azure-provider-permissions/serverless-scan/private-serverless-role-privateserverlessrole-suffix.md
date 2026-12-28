---
description: >-
  Review the Microsoft Azure permissions that Cortex Data Security requests for
  the Private serverless role (PrivateServerlessRole-{suffix}) in the Serverless
  Scan capability.
tags:
  - cortex-data-security
---

# Private serverless role (PrivateServerlessRole-{suffix})

Custom Azure RBAC role that lets Cortex Data Security approve the private endpoint connection used to scan private serverless functions. Azure Functions store their deployment package in an associated storage account, which in a hardened environment has public network access disabled. This role approves the private endpoint connection to that storage account so the serverless scanner can reach the package. It is a dedicated, single-permission role, separate from the base serverless scanning role, and is created only when you opt in to scanning private serverless functions.

|                  |                                                                                                                                                                                    |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Created when     | You opt in to private serverless function scanning. Requires serverless scanning to also be enabled.                                                                               |
| Assigned to      | Cortex Data Security service principal.                                                                                                                                            |
| Assignment scope | At account scope: A single subscription. At account group or organization scope: Each subscription within the management group used for onboarding, deployed through Azure Policy. |
| Where assigned   | In your onboarded environment, not the outpost environment.                                                                                                                        |
| Used by          | Cortex Data Security serverless scanner, on each scan cycle, to approve the private endpoint connection to the storage account that holds the function deployment package.         |

**`PrivateServerlessRole-{suffix}` permission:**

| Permission                                                                  | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Microsoft.Storage/storageAccounts/PrivateEndpointConnectionsApproval/action | Approve the private endpoint connection request on a storage account. This lets Cortex Data Security scan serverless functions whose deployment packages are stored in storage accounts that have public access disabled, so you get security coverage of your private Azure Functions without opening them to the internet. This is the least-privilege permission for that action: the role holds this one permission only, it is separate from the serverless scanning role that reads the function package, and it approves only the connection used for the scan. It does not access your data, keys, or blobs, and it does not change storage account configuration or network rules. Cortex Data Security requests it only when you opt in to both serverless scanning and connecting to private serverless functions. |
