---
description: >-
  Review the AWS policy that lets the Cortex Cloud DSPM scanner use encryption
  keys.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# DSPM encryption key policy (dspm-kms-access)

Customer-managed policy that lets the DSPM scanner use AWS KMS keys to read encrypted data in the accounts that you monitor. The policy also denies direct use of any KMS key in the outpost account.

|                  |                                                                                                     |
| ---------------- | --------------------------------------------------------------------------------------------------- |
| Created          | For every outpost.                                                                                  |
| Attached to      | The DSPM scanner role: `dspm_scanner` (Terraform) or `{name-prefix}-dspm-scanner` (CloudFormation). |
| Assignment scope | KMS keys in the accounts that you monitor. Each key must also give the scanner access.              |
| Used by          | The DSPM scanner VMs, to decrypt data for scans.                                                    |

**`dspm-kms-access` permissions:**

| Permission        | Purpose                                                                                                                                                                                                                          | Scope                                                                                                     |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `kms:*`           | Perform cryptographic operations. This broad permission is required to handle encrypted data during the scanning process. It allows the scanner to decrypt volumes or snapshots encrypted with KMS keys to perform the analysis. | Denied for KMS keys in the outpost account, unless the request comes through an AWS service               |
| `kms:Decrypt`     | Decrypt KMS-encrypted data during scanning.                                                                                                                                                                                      | All KMS keys, except keys in the outpost account that are used directly instead of through an AWS service |
| `kms:DescribeKey` | Retrieve metadata about a KMS key. Used to validate key configuration before decrypting Redshift (DSPM) data or customer data accessed by the DSPM scanner.                                                                      | All KMS keys, except keys in the outpost account that are used directly instead of through an AWS service |
