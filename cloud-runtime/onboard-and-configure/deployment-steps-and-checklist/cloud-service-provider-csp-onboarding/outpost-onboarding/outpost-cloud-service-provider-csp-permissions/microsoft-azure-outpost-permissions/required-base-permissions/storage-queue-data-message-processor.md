---
description: >-
  Review the Microsoft Azure outpost permissions that Cortex Cloud requests for
  the Storage Queue Data Message Processor role in the Required base permissions
  module.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Storage Queue Data Message Processor

The following Azure permissions are granted by the **Storage Queue Data Message Processor** role.

| Permission                                          | Assigned To (Component)                                                             | Applies To (Scope) | Principal (Identity)        | Description                                                                                                                                       |
| --------------------------------------------------- | ----------------------------------------------------------------------------------- | ------------------ | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Storage Queue Data Message Processor** (built-in) | `cortex-<resources_sufix>` (Resource Group) \[Condition: queue name like `*bc-sq*`] | Resource group     | Outpost app registration SP | Built-in role granting read/process access to Storage Queue messages used for outpost event processing. Conditioned to queues matching `*bc-sq*`. |
