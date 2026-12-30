---
description: >-
  Review the Google Cloud Platform (GCP) outpost permissions that Cortex Cloud
  requests for the roles/cloudkms.cryptoKeyEncrypterDecrypter role in the DSPM
  module.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# roles/cloudkms.cryptoKeyEncrypterDecrypter

The following GCP permissions are granted by the `roles/cloudkms.cryptoKeyEncrypterDecrypter` role.

| Permission                                   | Description                                                                                                                                                                                                   |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `roles/cloudkms.cryptoKeyEncrypterDecrypter` | Encrypt and decrypt data using Cloud KMS keys. This is essential for the DSPM scanner VM to handle encrypted data securely during scanning operations and to ensure communication artifacts remain protected. |
