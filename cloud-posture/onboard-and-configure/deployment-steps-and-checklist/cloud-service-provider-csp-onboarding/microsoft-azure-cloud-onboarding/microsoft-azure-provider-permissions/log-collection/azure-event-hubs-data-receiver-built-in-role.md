---
description: >-
  Review the Microsoft Azure permissions that Cortex Cloud requests for the
  Azure Event Hubs Data Receiver (Built-in role) in the Log Collection
  capability.
tags:
  - cortex-cloud
  - cortex-cloud-posture
---

# Azure Event Hubs Data Receiver (Built-in role)

Microsoft built-in Azure RBAC role granting receive access to messages in an Event Hub. Permissions are maintained and documented by Microsoft, and are not listed here.

|                  |                                                                                                                                                                                                     |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Created when     | Audit Logs capability enabled.                                                                                                                                                                      |
| Assigned to      | Customer-owned Audit UAMI cortexAuditUAMI-{suffix}.                                                                                                                                                 |
| Assignment scope | The Cortex Cloud-created Event Hub Namespace CortexEventHubNamespace-{suffix} only. No access to any customer-owned Event Hub.                                                                      |
| Used by          | Cortex Cloud, to read Activity Log (and at Tenant scope, Entra ID log) events from the Cortex Cloud-owned Event Hub. Cortex Cloud authenticates as the Audit UAMI via Workload Identity Federation. |
