---
description: >-
  Review the Microsoft Azure outpost permissions that Cortex Cloud requests for
  the private-endpoint-role role in the DSPM module.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# private-endpoint-role

The following Azure permissions are granted by the `private-endpoint-role` role.

| Permission                                  | Assigned To (Component)                     | Applies To (Scope) | Principal (Identity)        | Description                                                                                                                                                                     |
| ------------------------------------------- | ------------------------------------------- | ------------------ | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Microsoft.Network/operations/read`         | `cortex-<resources_sufix>` (Resource Group) | Resource group     | Outpost app registration SP | View available network-related operations. Validates that requested network configurations (private endpoints) are compatible with the current Azure environment.               |
| `Microsoft.Network/privateEndpoints/delete` | `cortex-<resources_sufix>` (Resource Group) | Resource group     | Outpost app registration SP | Delete private endpoints. Critical for network security hygiene and resource cleanup; removes temporary network resources used for private scanning.                            |
| `Microsoft.Network/privateEndpoints/read`   | `cortex-<resources_sufix>` (Resource Group) | Resource group     | Outpost app registration SP | View private endpoint properties. Provides visibility into private connections to resources like storage accounts, ensuring data scanning occurs over secure, private channels. |
| `Microsoft.Network/privateEndpoints/write`  | `cortex-<resources_sufix>` (Resource Group) | Resource group     | Outpost app registration SP | Create or update private endpoints. Establishes secure, isolated connections to managed services without exposing traffic to the public internet.                               |
