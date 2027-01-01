---
description: >-
  Review the Microsoft Azure permissions that Cortex Cloud uses to manage the
  public IP addresses of the outpost proxy VM.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Main outpost role ({resource-group-name}-cortex-role)

Custom Azure RBAC role that lets Cortex Cloud create, attach, and delete the public IP addresses of the proxy VM. This page lists only the permissions that the proxy uses.

|                  |                                                                                                    |
| ---------------- | -------------------------------------------------------------------------------------------------- |
| Created          | For every outpost.                                                                                 |
| Assigned to      | The service principal of the outpost app registration.                                             |
| Assignment scope | Outpost resource group. If **Outpost networking** is set to **Custom**, also your virtual network. |
| Used by          | Cortex Cloud, to give the proxy VM outbound internet access.                                       |

**`{resource-group-name}-cortex-role` permissions:**

| Permission                                        | Purpose                                                                                                                                             |
| ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Microsoft.Network/publicIPAddresses/delete`      | Delete unused public IP addresses. Critical for network security hygiene and cost management; cleans up temporary public IPs used by proxy VMs.     |
| `Microsoft.Network/publicIPAddresses/join/action` | Attach public IP addresses to the NIC of a proxy VM. Necessary for secure network configuration of the egress proxy.                                |
| `Microsoft.Network/publicIPAddresses/read`        | List existing static public IP addresses. Identifies available IPs that can be used by proxy VMs for egress traffic.                                |
| `Microsoft.Network/publicIPAddresses/write`       | Create or update public IP addresses. Provisions necessary public entry/exit points for the isolated environment's communication needs (proxy VMs). |
