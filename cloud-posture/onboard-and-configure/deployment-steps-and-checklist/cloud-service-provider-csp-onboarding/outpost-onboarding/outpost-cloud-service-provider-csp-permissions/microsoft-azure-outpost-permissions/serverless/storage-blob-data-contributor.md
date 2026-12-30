---
description: >-
  Review the Microsoft Azure outpost permissions that Cortex Cloud requests for
  the Storage Blob Data Contributor role in the Serverless module.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Storage Blob Data Contributor

The following Azure permissions are granted by the **Storage Blob Data Contributor** role.

| Permission                                   | Assigned To (Component)                                                                          | Applies To (Scope) | Principal (Identity)                                  | Description                                                                                                                                                   |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------ | ------------------ | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Storage Blob Data Contributor** (built-in) | `cortex-<resources_sufix>` (Resource Group) \[Condition: container `*bc-sc*` input/output paths] | Resource group     | serverless (`serverless-outpost-id`) managed identity | Built-in role granting the serverless scanner read/write access to communication blob storage (input/output containers). Conditioned to `*bc-sc*` containers. |
