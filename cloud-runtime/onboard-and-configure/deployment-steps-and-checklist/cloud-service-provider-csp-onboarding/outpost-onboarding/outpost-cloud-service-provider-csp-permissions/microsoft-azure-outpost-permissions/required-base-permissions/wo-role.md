---
description: >-
  Review the Microsoft Azure permissions that Cortex Cloud uses to manage
  scanner and proxy VMs in an outpost.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Main outpost role ({resource-group-name}-cortex-role)

Custom Azure RBAC role that lets Cortex Cloud create, network, and delete the temporary scanner and proxy VMs in the outpost.

|                  |                                                                                                    |
| ---------------- | -------------------------------------------------------------------------------------------------- |
| Created          | For every outpost.                                                                                 |
| Assigned to      | The service principal of the outpost app registration.                                             |
| Assignment scope | Outpost resource group. If **Outpost networking** is set to **Custom**, also your virtual network. |
| Used by          | Cortex Cloud, to manage scanner and proxy VMs.                                                     |

**`{resource-group-name}-cortex-role` permissions:**

| Permission                                                               | Purpose                                                                                                                                                                                                                             | Scope                  |
| ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| `Microsoft.Compute/locations/usages/read`                                | View regional usage and quota limits for compute resources. Ensures the outpost deployment stays within the Azure subscription's limits.                                                                                            | Outpost resource group |
| `Microsoft.Compute/skus/read`                                            | View available VM sizes (SKUs). Enables dynamic size selection for scanner or proxy VMs based on availability and requirements.                                                                                                     | Outpost resource group |
| `Microsoft.Compute/virtualMachines/delete`                               | Delete a scanner or proxy VM. Necessary for secure lifecycle management; cleans up temporary VMs after a security task is complete.                                                                                                 | Outpost resource group |
| `Microsoft.Compute/virtualMachines/read`                                 | View the properties of a scanner or proxy VM. Allows the system to verify status and configuration of the ephemeral VMs used for scanning.                                                                                          | Outpost resource group |
| `Microsoft.Compute/virtualMachines/write`                                | Create a scanner or proxy VM. Core provisioning permission required to dynamically deploy ephemeral scanner or proxy VMs spun up to perform specific security tasks.                                                                | Outpost resource group |
| `Microsoft.ManagedIdentity/userAssignedIdentities/assign/action`         | Assign a user-assigned managed identity to a resource. Facilitates secure, credential-less access by associating an identity with outpost resources, eliminating stored static credentials.                                         | Outpost resource group |
| `Microsoft.Network/applicationSecurityGroups/joinIpConfiguration/action` | Attach a NIC IP configuration to an Application Security Group. Allows logical grouping of VMs for network security segmentation so scanner or proxy VMs inherit the correct security policies.                                     | Outpost resource group |
| `Microsoft.Network/networkInterfaces/delete`                             | Delete NICs. Critical for network security hygiene; cleans up temporary or unused network resources to prevent dangling resources.                                                                                                  | Outpost resource group |
| `Microsoft.Network/networkInterfaces/read`                               | View NIC properties. Provides visibility into the network configuration of scanner and proxy VMs.                                                                                                                                   | Outpost resource group |
| `Microsoft.Network/networkInterfaces/write`                              | Create or update NICs. Required to configure the network for secure and isolated communication for scanner/proxy VMs.                                                                                                               | Outpost resource group |
| `Microsoft.Network/networkSecurityGroups/join/action`                    | Associate NICs or subnets with a Network Security Group (NSG). Applies specific traffic-filtering rules to scanner resources so they operate within a secured network boundary.                                                     | Outpost resource group |
| `Microsoft.Network/virtualNetworks/subnets/join/action`                  | Attach NICs to a subnet. Places the scanner or proxy VM into the designated virtual network subnet so it operates within the defined network topology.                                                                              | Outpost resource group |
| `Microsoft.Network/virtualNetworks/subnets/join/action`                  | Allows the scanner NIC to join the customer-supplied subnet, which lives outside the outpost resource group. The workload-orchestrator role is additionally assigned on the customer VNet to avoid `403 LinkedAuthorizationFailed`. | Your virtual network   |
| `Microsoft.ResourceGraph/resources/read`                                 | Query spot eviction history rates using Azure Resource Graph. Enables dynamic and cost-effective VM size selection by predicting spot instance stability.                                                                           | Outpost resource group |
