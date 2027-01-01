---
description: >-
  Review the Google Cloud permissions that Cortex Data Security uses for
  registry scans in an outpost, organized by role.
tags:
  - cortex-data-security
---

# Registry permissions

Registry permissions let the outpost scan the images in your container registries. The scanner reads the registry credentials that it needs from Secret Manager.

The following table lists the roles that registry scanning uses:

| Role or policy                                                                                                     | Description                                                                                                                                                                                   | Created                                                                                         |
| ------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| [Secret management role (dspmSecretManager\_{suffix})](registry/dspmsecretmanager)                                 | Lets Cortex Data Security create, update, and delete the secrets that store credentials for scans. Covers only the outpost project, and doesn't include permission to read the secret values. | For every outpost                                                                               |
| [Monitored project (customer-granted)](registry/monitored-project-customer-granted)                                | Permissions that apply in the project that you monitor, not in the outpost project.                                                                                                           | By you, in the project that you monitor. The outpost template doesn't create these permissions. |
| [Secret Manager Secret Accessor (roles/secretmanager.secretAccessor)](registry/roles-secretmanager-secretaccessor) | Lets the registry scanner read the credentials for scans. Covers only the outpost project.                                                                                                    | For every outpost                                                                               |
