---
description: >-
  Review the Google Cloud permissions that Cortex Cloud uses in monitored
  projects for registry outpost scans.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Monitored project (customer-granted)

These permissions apply in the Google Cloud project that you monitor, not in the outpost project. Cortex Cloud uses them at runtime for registry scans.

|                  |                                                                                                 |
| ---------------- | ----------------------------------------------------------------------------------------------- |
| Created          | By you, in the project that you monitor. The outpost template doesn't create these permissions. |
| Assignment scope | The project that you monitor.                                                                   |
| Used by          | Cortex Cloud and the scanner VMs, for registry scans.                                           |

**Monitored project permissions:**

| Permission                       | Purpose                                                                                                                                                                                                                                                                         |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `secretmanager.secrets.update`   | Update secret metadata. This is used to modify labels or settings on secrets, such as marking them for replication or tracking ownership. This runtime permission is needed at the monitored project level, not at the outpost project.                                         |
| `secretmanager.versions.access`  | Access secret payloads. This permission allows the scanner to retrieve the actual sensitive value (e.g., a password) stored in a secret version to authenticate against a target. This runtime permission is needed at the monitored project level, not at the outpost project. |
| `secretmanager.versions.destroy` | Destroy a secret version. This permanently removes a specific version of a secret payload, ensuring that old credentials cannot be recovered. This runtime permission is needed at the monitored project level, not at the outpost project.                                     |
| `secretmanager.versions.disable` | Disable a secret version. This makes a specific version of a secret inaccessible, which can be used to revoke access to old credentials immediately. This runtime permission is needed at the monitored project level, not at the outpost project.                              |
| `secretmanager.versions.enable`  | Enable a secret version. This allows a previously disabled secret version to be accessed again if necessary for a specific operation. This runtime permission is needed at the monitored project level, not at the outpost project.                                             |
| `secretmanager.versions.get`     | View secret version metadata. This allows the system to check the state (enabled/disabled) of a secret version before attempting to access it. This runtime permission is needed at the monitored project level, not at the outpost project.                                    |
| `secretmanager.versions.list`    | List secret versions. This provides a history of the values stored in a secret, allowing for management of version lifecycle and cleanup. This runtime permission is needed at the monitored project level, not at the outpost project.                                         |
