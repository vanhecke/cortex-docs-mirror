---
description: >-
  Review the Amazon Web Services (AWS) outpost permissions that Cortex Cloud
  requests for the dspm-kms-access policy in the Required base permissions
  module.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# dspm-kms-access

The following AWS permissions are granted by the `dspm-kms-access` policy.

| Permission        | Scope                                                                                                                    | Used By IAM Roles               | Description                                                                                                                                                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `kms:*`           | Keys must be accessed through a legitimate, identified AWS service (such as S3, RDS, EC2, and so on).                    | `dspm_scanner`                  | Perform cryptographic operations. This broad permission is required to handle encrypted data during the scanning process. It allows the scanner to decrypt volumes or snapshots encrypted with KMS keys to perform the analysis. |
| `kms:Decrypt`     | Redshift: keys accessed via the `redshift-serverless` service; DSPM: any key the scanner is otherwise granted access to. | `dspm_scanner`, `gcp_saas_role` | Decrypt KMS-encrypted data during scanning.                                                                                                                                                                                      |
| `kms:DescribeKey` | Redshift: keys accessed via the `redshift-serverless` service; DSPM: any key the scanner is otherwise granted access to. | `dspm_scanner`, `gcp_saas_role` | Retrieve metadata about a KMS key. Used to validate key configuration before decrypting Redshift (DSPM) data or customer data accessed by the DSPM scanner.                                                                      |
