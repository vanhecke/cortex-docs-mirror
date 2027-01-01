---
description: >-
  Review the Microsoft Azure permissions that Cortex Data Security uses to
  create private endpoints for scans in an outpost.
tags:
  - cortex-data-security
---

# Private endpoint role ({resource-group-name}-private-endpoint-role)

Custom Azure RBAC role that lets Cortex Data Security create and delete private endpoints in the outpost. The scanners use the private endpoints to reach resources, such as storage accounts, without public network access.

|                  |                                                                           |
| ---------------- | ------------------------------------------------------------------------- |
| Created          | For every outpost.                                                        |
| Assigned to      | The service principal of the outpost app registration.                    |
| Assignment scope | Outpost resource group only.                                              |
| Used by          | Cortex Data Security, to set up and remove private connections for scans. |

**`{resource-group-name}-private-endpoint-role` permissions:**

| Permission                                  | Purpose                                                                                                                                                                         |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Microsoft.Network/operations/read`         | View available network-related operations. Validates that requested network configurations (private endpoints) are compatible with the current Azure environment.               |
| `Microsoft.Network/privateEndpoints/delete` | Delete private endpoints. Critical for network security hygiene and resource cleanup; removes temporary network resources used for private scanning.                            |
| `Microsoft.Network/privateEndpoints/read`   | View private endpoint properties. Provides visibility into private connections to resources like storage accounts, ensuring data scanning occurs over secure, private channels. |
| `Microsoft.Network/privateEndpoints/write`  | Create or update private endpoints. Establishes secure, isolated connections to managed services without exposing traffic to the public internet.                               |
