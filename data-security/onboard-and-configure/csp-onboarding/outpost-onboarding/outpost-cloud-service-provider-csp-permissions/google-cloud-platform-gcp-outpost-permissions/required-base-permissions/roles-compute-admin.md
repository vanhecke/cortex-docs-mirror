---
description: >-
  Review the Google Cloud role that Cortex Data Security uses to manage scanner
  and proxy VMs in an outpost.
tags:
  - cortex-data-security
---

# Compute Admin (roles/compute.admin)

Google Cloud predefined role that lets Cortex Data Security create, manage, and delete the temporary VMs, disks, and snapshots for scans. The role covers only the outpost project.

|                  |                                                             |
| ---------------- | ----------------------------------------------------------- |
| Created          | For every outpost.                                          |
| Assigned to      | The Cortex Data Security service account (`cortex-engine`). |
| Assignment scope | Outpost project only.                                       |
| Used by          | Cortex Data Security, to manage scanner and proxy VMs.      |

**`roles/compute.admin` permissions:**

| Permission            | Purpose                                                                                                                                                                                                                                                        |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `roles/compute.admin` | Grant full administrative control over Compute Engine resources. This allows the outpost to dynamically provision, manage, and delete Virtual Machines, disks, and networks required for scanning operations, ensuring resources are only running when needed. |
