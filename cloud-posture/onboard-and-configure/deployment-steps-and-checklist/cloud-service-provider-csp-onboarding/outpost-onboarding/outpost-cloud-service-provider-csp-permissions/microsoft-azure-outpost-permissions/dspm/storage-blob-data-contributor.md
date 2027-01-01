---
description: >-
  Review the Microsoft Azure role that lets the Cortex Cloud DSPM scanner store
  scan data and results in an outpost.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Storage Blob Data Contributor (Built-in role)

Microsoft built-in role that lets the DSPM scanner read and write blobs in the outpost's communication and artifact containers. The artifact containers store temporary data for DSPM scans.

|                  |                                                                                                                   |
| ---------------- | ----------------------------------------------------------------------------------------------------------------- |
| Created          | For every outpost.                                                                                                |
| Assigned to      | The DSPM scanner managed identity (`dspm-{suffix}`).                                                              |
| Assignment scope | Outpost resource group only. The role can read and write blobs only in the communication and artifact containers. |
| Used by          | The DSPM scanner VMs, to read scan input and store scan data and results.                                         |

**Storage Blob Data Contributor permissions:**

| Permission                                   | Purpose                                                                                                                                                                |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Storage Blob Data Contributor** (built-in) | Built-in role granting the DSPM scanner read/write access to communication blob storage and artifact containers. Conditioned to `*bc-sc*` and `*artifact*` containers. |
