---
description: >-
  Review the Microsoft Azure role that lets Cortex Data Security read messages
  about new scan data in an outpost.
tags:
  - cortex-data-security
---

# Storage Queue Data Message Processor (Built-in role)

Microsoft built-in role that lets Cortex Data Security read and process messages in the outpost's communication queues. The messages tell Cortex Data Security that new scan data is available.

|                  |                                                                                                       |
| ---------------- | ----------------------------------------------------------------------------------------------------- |
| Created          | For every outpost.                                                                                    |
| Assigned to      | The service principal of the outpost app registration.                                                |
| Assignment scope | Outpost resource group only. The role can read and process messages only in the communication queues. |
| Used by          | Cortex Data Security, to find out when scan data is ready.                                            |

**Storage Queue Data Message Processor permissions:**

| Permission                                          | Purpose                                                                                                                                           |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Storage Queue Data Message Processor** (built-in) | Built-in role granting read/process access to Storage Queue messages used for outpost event processing. Conditioned to queues matching `*bc-sq*`. |
