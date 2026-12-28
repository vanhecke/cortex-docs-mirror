---
description: >-
  Review the Microsoft Azure permissions that Cortex Cloud requests for the
  Storage Blob Data Contributor (Built-in role) in the Log Collection
  capability.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Storage Blob Data Contributor (Built-in role)

Microsoft built-in Azure RBAC role granting read, write, and delete access to blob data in a Storage Account. Permissions are maintained and documented by Microsoft, and are not listed here.

|                  |                                                                                                             |
| ---------------- | ----------------------------------------------------------------------------------------------------------- |
| Created when     | Audit Logs capability enabled.                                                                              |
| Assigned to      | Customer-owned Audit UAMI `cortexAuditUAMI-{suffix}`.                                                       |
| Assignment scope | The Cortex Cloud-created Storage Account cxa{suffix} only. No access to any customer-owned Storage Account. |
| Used by          | Cortex Cloud, to write Event Hub processing checkpoints (offsets and sequence numbers, no customer data).   |
