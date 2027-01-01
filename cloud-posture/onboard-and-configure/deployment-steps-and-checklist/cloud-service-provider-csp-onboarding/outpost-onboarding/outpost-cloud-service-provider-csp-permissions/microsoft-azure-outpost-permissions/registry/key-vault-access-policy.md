---
description: >-
  Review the Microsoft Azure Key Vault permissions that the Cortex Cloud
  registry scanner uses in an outpost.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Key Vault access policy

Access policy that lets the registry scanner read the secrets that it needs from the outpost key vault, such as registry credentials.

|                  |                                                                                                                                             |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Created          | For outposts that you deployed with an earlier template. The current template gives the same access through a read-only Azure role instead. |
| Assigned to      | The registry scanner managed identity (`registry-{suffix}`).                                                                                |
| Assignment scope | The outpost key vault.                                                                                                                      |
| Used by          | The registry scanner VMs, to read the credentials that a scan needs.                                                                        |

**Key Vault access policy permissions:**

| Permission                    | Purpose                                                                                                                                          |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Key Vault secrets: get / list | Key Vault access policy granting the registry scanner read access to secrets (e.g. unmanaged registry credentials) needed during registry scans. |
