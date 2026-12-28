---
description: >-
  Review the Microsoft Azure Log Collection permissions that Cortex Data
  Security requests during cloud onboarding, organized by role and policy.
tags:
  - cortex-data-security
---

# Log Collection permissions

Conditional (opt-in). Deployed only when the customer enables Audit Logs. Routes Azure Activity Log (and at Tenant scope, Entra ID logs) to a Cortex Data Security-owned Event Hub, read by a dedicated Audit UAMI.

The following table lists the roles and policies that Cortex Data Security uses for Log Collection:

| Role or policy                                                                                                | Description                                                                                                   | Created when                   |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| [Azure Event Hubs Data Receiver (Built-in role)](log-collection/azure-event-hubs-data-receiver-built-in-role) | Microsoft built-in Azure RBAC role granting receive access to messages in an Event Hub.                       | Audit Logs capability enabled. |
| [Storage Blob Data Contributor (Built-in role)](log-collection/storage-blob-data-contributor-built-in-role)   | Microsoft built-in Azure RBAC role granting read, write, and delete access to blob data in a Storage Account. | Audit Logs capability enabled. |
