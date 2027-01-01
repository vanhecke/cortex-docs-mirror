---
description: >-
  Review the Google Cloud role that Cortex XSIAM uses to read information about
  encryption keys in an outpost.
tags:
  - cortex-xsiam
---

# Cloud KMS Viewer (roles/cloudkms.viewer)

Google Cloud predefined role that lets Cortex XSIAM read information about the Cloud KMS keys and key rings in the outpost project. The role is read-only.

|                  |                                                           |
| ---------------- | --------------------------------------------------------- |
| Created          | For every outpost.                                        |
| Assigned to      | The Cortex XSIAM service account (`cortex-engine`).       |
| Assignment scope | Outpost project only.                                     |
| Used by          | Cortex XSIAM, to find the encryption keys for DSPM scans. |

**`roles/cloudkms.viewer` permissions:**

| Permission              | Purpose                                                                                                                                                                                                     |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `roles/cloudkms.viewer` | Read metadata of cryptographic keys and key rings. This allows the scanner VM to identify and validate the keys required for encryption operations, ensuring the correct keys are used for data protection. |
