---
description: >-
  Review the Microsoft Azure outpost permissions that Cortex Cloud requests for
  the Key Vault access policy role in the Registry module.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Key Vault access policy

The following Azure permissions are granted by the **Key Vault access policy** role.

| Permission                    | Assigned To (Component)                       | Applies To (Scope) | Principal (Identity)                              | Description                                                                                                                                      |
| ----------------------------- | --------------------------------------------- | ------------------ | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Key Vault secrets: get / list | `cortex-<keyvault>` (Key Vault access policy) | Resource group     | registry (`registry-outpost-id`) managed identity | Key Vault access policy granting the registry scanner read access to secrets (e.g. unmanaged registry credentials) needed during registry scans. |
