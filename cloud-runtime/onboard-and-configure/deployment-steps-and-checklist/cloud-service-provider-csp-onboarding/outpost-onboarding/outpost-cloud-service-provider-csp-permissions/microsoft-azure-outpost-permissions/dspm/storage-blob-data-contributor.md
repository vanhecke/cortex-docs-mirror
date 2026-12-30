---
description: >-
  Review the Microsoft Azure outpost permissions that Cortex Cloud requests for
  the Storage Blob Data Contributor role in the DSPM module.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Storage Blob Data Contributor

The following Azure permissions are granted by the **Storage Blob Data Contributor** role.

| Permission                                   | Assigned To (Component)                                                                                           | Applies To (Scope) | Principal (Identity)                      | Description                                                                                                                                                            |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ------------------ | ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Storage Blob Data Contributor** (built-in) | `cortex-<resources_sufix>` (Resource Group) \[Condition: container `*bc-sc*` input/output paths AND `*artifact*`] | Resource group     | dspm (`dspm-outpost-id`) managed identity | Built-in role granting the DSPM scanner read/write access to communication blob storage and artifact containers. Conditioned to `*bc-sc*` and `*artifact*` containers. |
