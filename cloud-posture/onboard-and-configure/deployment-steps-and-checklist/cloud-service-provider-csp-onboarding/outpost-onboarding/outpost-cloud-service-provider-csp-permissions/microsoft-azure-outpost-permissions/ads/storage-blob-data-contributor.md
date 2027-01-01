---
description: >-
  Review the Microsoft Azure role that lets the Cortex Cloud ADS scanner store
  scan results in an outpost.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Storage Blob Data Contributor (Built-in role)

Microsoft built-in role that lets the ADS scanner read scan input from, and write results to, the outpost's communication containers.

|                  |                                                                                                      |
| ---------------- | ---------------------------------------------------------------------------------------------------- |
| Created          | For every outpost.                                                                                   |
| Assigned to      | The ADS scanner managed identity (`saas-{suffix}`).                                                  |
| Assignment scope | Outpost resource group only. The role can read and write blobs only in the communication containers. |
| Used by          | The ADS scanner VMs, to read scan input and store scan results.                                      |

**Storage Blob Data Contributor permissions:**

| Permission                                   | Purpose                                                                                                                                                          |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Storage Blob Data Contributor** (built-in) | Built-in role granting the ADS/agentless scanner read/write access to communication blob storage (input/output containers). Conditioned to `*bc-sc*` containers. |
