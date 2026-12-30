---
description: >-
  Review the Amazon Web Services (AWS) outpost permissions that Cortex Cloud
  requests for the redshit-operations policy in the Required base permissions
  module.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# redshit-operations

The following AWS permissions are granted by the `redshit-operations` policy.

| Permission                      | Scope                                                                                                                    | Used By IAM Roles               | Description                                                                                                                                                                                                     |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ec2:DescribeAvailabilityZones` | `*`                                                                                                                      | `gcp_saas_role`                 | List availability zones. This permission enables Cortex to determine the optimal location for deploying scanner resources, ensuring high availability and compliance with regional data residency requirements. |
| `kms:CreateGrant`               | Keys accessed via the `redshift-serverless` service.                                                                     | `gcp_saas_role`                 | Create a KMS grant. Required so Redshift Serverless (DSPM) can use the relevant KMS key on Cortex's behalf during data classification scans.                                                                    |
| `kms:Decrypt`                   | Redshift: keys accessed via the `redshift-serverless` service; DSPM: any key the scanner is otherwise granted access to. | `dspm_scanner`, `gcp_saas_role` | Decrypt KMS-encrypted data during scanning.                                                                                                                                                                     |
| `kms:DescribeKey`               | Redshift: keys accessed via the `redshift-serverless` service; DSPM: any key the scanner is otherwise granted access to. | `dspm_scanner`, `gcp_saas_role` | Retrieve metadata about a KMS key. Used to validate key configuration before decrypting Redshift (DSPM) data or customer data accessed by the DSPM scanner.                                                     |
