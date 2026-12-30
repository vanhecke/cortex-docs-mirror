---
description: >-
  Review the Microsoft Azure outpost permissions that Cortex Cloud requests for
  the wo-role role in the DSPM module.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# wo-role

The following Azure permissions are granted by the `wo-role` role.

| Permission                       | Assigned To (Component)                     | Applies To (Scope) | Principal (Identity)        | Description                                                                                                                                                                                                                              |
| -------------------------------- | ------------------------------------------- | ------------------ | --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Microsoft.Compute/disks/delete` | `cortex-<resources_sufix>` (Resource Group) | Resource group     | Outpost app registration SP | Delete disks after scanning has finished. Critical for remediation and resource hygiene, preventing data exfiltration and reducing the attack surface; ensures temporary disks used during analysis do not remain as dangling resources. |
| `Microsoft.Compute/disks/read`   | `cortex-<resources_sufix>` (Resource Group) | Resource group     | Outpost app registration SP | Retrieve disk metadata. Used to identify disk properties and states, such as detecting dangling disks, ensuring accurate inventory and assessment of storage resources within the environment.                                           |
| `Microsoft.Compute/disks/write`  | `cortex-<resources_sufix>` (Resource Group) | Resource group     | Outpost app registration SP | Create a disk from a snapshot before attaching it to a workload. Essential for dynamic scanning and analysis without affecting the live environment; allows creation of a temporary disk copy to be analyzed securely by the scanner.    |
