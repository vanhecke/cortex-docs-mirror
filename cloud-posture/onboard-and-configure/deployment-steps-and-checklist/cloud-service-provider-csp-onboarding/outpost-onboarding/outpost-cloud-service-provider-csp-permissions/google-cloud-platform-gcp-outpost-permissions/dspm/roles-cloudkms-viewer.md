---
description: >-
  Review the Google Cloud role that Cortex Cloud uses to read information about
  encryption keys in an outpost.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Cloud KMS Viewer (roles/cloudkms.viewer)

Google Cloud predefined role that lets Cortex Cloud read information about the Cloud KMS keys and key rings in the outpost project. The role is read-only.

|                  |                                                           |
| ---------------- | --------------------------------------------------------- |
| Created          | For every outpost.                                        |
| Assigned to      | The Cortex Cloud service account (`cortex-engine`).       |
| Assignment scope | Outpost project only.                                     |
| Used by          | Cortex Cloud, to find the encryption keys for DSPM scans. |

**`roles/cloudkms.viewer` permissions:**

| Permission              | Purpose                                                                                                                                                                                                     |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `roles/cloudkms.viewer` | Read metadata of cryptographic keys and key rings. This allows the scanner VM to identify and validate the keys required for encryption operations, ensuring the correct keys are used for data protection. |
