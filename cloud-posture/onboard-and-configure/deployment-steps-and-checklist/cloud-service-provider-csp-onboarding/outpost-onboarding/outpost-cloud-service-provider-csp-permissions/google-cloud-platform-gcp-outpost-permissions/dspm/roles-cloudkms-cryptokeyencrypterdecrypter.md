---
description: >-
  Review the Google Cloud role that Cortex Cloud uses to encrypt and decrypt
  data for DSPM scans in an outpost.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Cloud KMS CryptoKey Encrypter/Decrypter (roles/cloudkms.cryptoKeyEncrypterDecrypter)

Google Cloud predefined role that lets Cortex Cloud encrypt and decrypt data with the Cloud KMS keys in the outpost project.

|                  |                                                        |
| ---------------- | ------------------------------------------------------ |
| Created          | For every outpost.                                     |
| Assigned to      | The Cortex Cloud service account (`cortex-engine`).    |
| Assignment scope | Outpost project only.                                  |
| Used by          | Cortex Cloud, to handle encrypted data for DSPM scans. |

**`roles/cloudkms.cryptoKeyEncrypterDecrypter` permissions:**

| Permission                                   | Purpose                                                                                                                                                                                                       |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `roles/cloudkms.cryptoKeyEncrypterDecrypter` | Encrypt and decrypt data using Cloud KMS keys. This is essential for the DSPM scanner VM to handle encrypted data securely during scanning operations and to ensure communication artifacts remain protected. |
