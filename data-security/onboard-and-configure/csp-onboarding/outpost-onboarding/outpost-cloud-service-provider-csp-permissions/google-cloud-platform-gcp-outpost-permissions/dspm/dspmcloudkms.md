---
description: >-
  Review the Google Cloud permissions that Cortex Data Security uses to manage
  encryption keys for DSPM scans in an outpost.
tags:
  - cortex-data-security
---

# DSPM Cloud KMS role (dspmCloudKMS\_{suffix})

Custom IAM role that lets Cortex Data Security create and manage Cloud KMS keys in the outpost project. The keys keep data encrypted during DSPM scans.

|                  |                                                                     |
| ---------------- | ------------------------------------------------------------------- |
| Created          | For every outpost.                                                  |
| Assigned to      | The Cortex Data Security service account (`cortex-engine`).         |
| Assignment scope | Outpost project only.                                               |
| Used by          | Cortex Data Security, to manage the encryption keys for DSPM scans. |

**`dspmCloudKMS_{suffix}` permissions:**

| Permission                                | Purpose                                                                                                                                                                                                                      |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `cloudkms.cryptoKeys.create`              | Create a new cryptographic key. This key is used specifically for Bigtable encryption operations. It ensures that data extracted or processed during Bigtable scanning remains encrypted and secure.                         |
| `cloudkms.cryptoKeys.getIamPolicy`        | Retrieve the IAM policy for a cryptographic key. This allows the system to verify access permissions for the keys used in Bigtable encryption, ensuring that only authorized entities can use them.                          |
| `cloudkms.cryptoKeys.setIamPolicy`        | Set the IAM policy for a cryptographic key. This is required to grant the necessary permissions to the scanner service account so it can use the key for Bigtable encryption operations.                                     |
| `cloudkms.cryptoKeys.update`              | Modify the properties of a cryptographic key. This is used to manage the configuration of keys used for Bigtable encryption, such as updating labels or rotation schedules.                                                  |
| `cloudkms.cryptoKeyVersions.create`       | Create a new version for a cryptographic key. This is used to rotate keys or generate new key material specifically for Bigtable encryption operations.                                                                      |
| `cloudkms.cryptoKeyVersions.destroy`      | Permanently destroy a cryptographic key version. This allows for the secure cleanup of key material that is no longer needed after Bigtable scanning is complete, preventing clutter and reducing the risk of key reuse.     |
| `cloudkms.cryptoKeyVersions.get`          | Retrieve the details and metadata of a cryptographic key version. This provides necessary context about the key being used for Bigtable encryption, such as its state and algorithm, to ensure the correct key is applied.   |
| `cloudkms.cryptoKeyVersions.list`         | List all versions of a cryptographic key. This allows the system to identify available key versions for Bigtable encryption and manage their lifecycle effectively during the scanning process.                              |
| `cloudkms.cryptoKeyVersions.update`       | Modify the settings and state of a cryptographic key version. This is used to enable or disable key versions used for Bigtable encryption as needed, ensuring control over key usage.                                        |
| `cloudkms.cryptoKeyVersions.useToDecrypt` | Use a cryptographic key version to decrypt data. This permission is essential for the scanner to read and analyze encrypted Bigtable data during the scanning process, enabling the classification of sensitive information. |
| `cloudkms.cryptoKeyVersions.useToEncrypt` | Use a cryptographic key version to encrypt data. This ensures that any data written or processed during the Bigtable scan is securely encrypted, maintaining data confidentiality throughout the operation.                  |
| `cloudkms.keyRings.create`                | Create a new key ring. This is used to organize and hold the cryptographic keys required for Bigtable encryption in a logical group within the project.                                                                      |
