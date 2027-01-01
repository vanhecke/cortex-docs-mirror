---
description: >-
  Review the Google Cloud permissions that Cortex Data Security uses to manage
  the credentials for registry scans in an outpost.
tags:
  - cortex-data-security
---

# Secret management role (dspmSecretManager\_{suffix})

Custom IAM role that lets Cortex Data Security manage the secrets that store credentials for scan targets. The role doesn't include permission to read the secret values.

|                  |                                                                     |
| ---------------- | ------------------------------------------------------------------- |
| Created          | For every outpost.                                                  |
| Assigned to      | The Cortex Data Security service account (`cortex-engine`).         |
| Assignment scope | Outpost project only.                                               |
| Used by          | Cortex Data Security, to manage the credentials for registry scans. |

**`dspmSecretManager_{suffix}` permissions:**

| Permission                     | Purpose                                                                                                                                                                          |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `secretmanager.secrets.create` | Create a new secret. This is used to securely store credentials or configuration data required by the scanner, such as temporary database passwords, to connect to scan targets. |
| `secretmanager.secrets.delete` | Delete a secret. This allows the system to clean up and remove secrets once they are no longer needed, preventing sensitive data from persisting in the environment.             |
| `secretmanager.secrets.get`    | View secret metadata. This allows the system to verify the configuration and existence of secrets used by the scanner without revealing the payload.                             |
| `secretmanager.secrets.list`   | List secrets. This provides visibility into the secrets managed within the project, allowing the system to identify those related to scanning operations.                        |
| `secretmanager.versions.add`   | Add a new secret version. This allows the system to update the stored secret value, for example, when rotating temporary credentials for a new scan.                             |
