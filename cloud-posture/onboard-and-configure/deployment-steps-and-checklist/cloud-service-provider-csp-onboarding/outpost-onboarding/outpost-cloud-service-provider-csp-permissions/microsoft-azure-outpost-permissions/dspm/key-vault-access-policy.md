---
description: >-
  Review the Microsoft Azure outpost permissions that Cortex Cloud requests for
  the Key Vault access policy role in the DSPM module.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Key Vault access policy

The following Azure permissions are granted by the **Key Vault access policy** role.

| Permission                    | Assigned To (Component)                       | Applies To (Scope) | Principal (Identity)                      | Description                                                                                                       |
| ----------------------------- | --------------------------------------------- | ------------------ | ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Key Vault secrets: get / list | `cortex-<keyvault>` (Key Vault access policy) | Resource group     | dspm (`dspm-outpost-id`) managed identity | Key Vault access policy granting the DSPM scanner read access to secrets needed during data classification scans. |
