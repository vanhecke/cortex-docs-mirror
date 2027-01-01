---
description: >-
  Review the Microsoft Azure role that lets Cortex XDR exchange scan data with
  the outpost scanners through blob storage.
tags:
  - cortex-xdr
---

# Storage Blob Data Contributor (Built-in role)

Microsoft built-in role that lets Cortex XDR exchange scan data with the scanners through the outpost's communication containers. The scanner VMs don't connect to Cortex XDR directly.

|                  |                                                                                                      |
| ---------------- | ---------------------------------------------------------------------------------------------------- |
| Created          | For every outpost.                                                                                   |
| Assigned to      | The service principal of the outpost app registration.                                               |
| Assignment scope | Outpost resource group only. The role can read and write blobs only in the communication containers. |
| Used by          | Cortex XDR, to send scan input and collect scan results.                                             |

**Storage Blob Data Contributor permissions:**

| Permission                                   | Purpose                                                                                                                                |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **Storage Blob Data Contributor** (built-in) | Built-in role granting read/write access to communication blob storage (input/output containers). Conditioned to `*bc-sc*` containers. |
