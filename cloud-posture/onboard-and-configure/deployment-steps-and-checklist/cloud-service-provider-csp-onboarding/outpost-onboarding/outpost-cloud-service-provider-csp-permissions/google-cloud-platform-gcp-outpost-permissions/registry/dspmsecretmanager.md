---
description: >-
  Review the Google Cloud Platform (GCP) outpost permissions that Cortex Cloud
  requests for the dspmSecretManager role in the Registry module.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# dspmSecretManager

The following GCP permissions are granted by the `dspmSecretManager` role.

| Permission                     | Description                                                                                                                                                                      |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `secretmanager.secrets.create` | Create a new secret. This is used to securely store credentials or configuration data required by the scanner, such as temporary database passwords, to connect to scan targets. |
| `secretmanager.secrets.delete` | Delete a secret. This allows the system to clean up and remove secrets once they are no longer needed, preventing sensitive data from persisting in the environment.             |
| `secretmanager.secrets.get`    | View secret metadata. This allows the system to verify the configuration and existence of secrets used by the scanner without revealing the payload.                             |
| `secretmanager.secrets.list`   | List secrets. This provides visibility into the secrets managed within the project, allowing the system to identify those related to scanning operations.                        |
| `secretmanager.versions.add`   | Add a new secret version. This allows the system to update the stored secret value, for example, when rotating temporary credentials for a new scan.                             |
