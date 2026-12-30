---
description: >-
  Review the Microsoft Azure outpost permissions that Cortex Cloud requests for
  the Key Vault access policy role in the Required base permissions module.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Key Vault access policy

The following Azure permissions are granted by the **Key Vault access policy** role.

| Permission                                           | Assigned To (Component)                       | Applies To (Scope) | Principal (Identity)        | Description                                                                                                                                               |
| ---------------------------------------------------- | --------------------------------------------- | ------------------ | --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Key Vault secrets: get / delete / list / purge / set | `cortex-<keyvault>` (Key Vault access policy) | Resource group     | Outpost app registration SP | Key Vault access policy granting the orchestrator full secret lifecycle management for secrets used by the outpost (e.g. unmanaged registry credentials). |
