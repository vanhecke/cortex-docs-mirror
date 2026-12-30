---
description: >-
  Review the Google Cloud Platform (GCP) outpost permissions that Cortex Cloud
  requests for the roles/cloudkms.viewer role in the DSPM module.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# roles/cloudkms.viewer

The following GCP permissions are granted by the `roles/cloudkms.viewer` role.

| Permission              | Description                                                                                                                                                                                                 |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `roles/cloudkms.viewer` | Read metadata of cryptographic keys and key rings. This allows the scanner VM to identify and validate the keys required for encryption operations, ensuring the correct keys are used for data protection. |
