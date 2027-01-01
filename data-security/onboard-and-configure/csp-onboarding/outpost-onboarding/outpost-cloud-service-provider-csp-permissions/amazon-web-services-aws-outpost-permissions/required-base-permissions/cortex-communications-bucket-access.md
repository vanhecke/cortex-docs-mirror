---
description: >-
  Review the AWS policy that lets Cortex Data Security exchange scan data with
  the outpost scanners through the communication buckets.
tags:
  - cortex-data-security
---

# Communication bucket access policy (cortex-communications-bucket-access)

Customer-managed policy that lets Cortex Data Security exchange scan data with the scanners through the outpost's communication buckets. The scanner VMs don't connect to Cortex Data Security directly.

|                  |                                                                                                       |
| ---------------- | ----------------------------------------------------------------------------------------------------- |
| Created          | For every outpost.                                                                                    |
| Attached to      | The main outpost role: `gcp_saas_role` (Terraform) or `{name-prefix}-gcp-saas-role` (CloudFormation). |
| Assignment scope | Outpost account only.                                                                                 |
| Used by          | Cortex Data Security, to send scan input and collect scan results.                                    |

**`cortex-communications-bucket-access` permissions:**

| Permission               | Purpose                                                                                                                                                                                                                                   | Scope                                |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| `s3:GetObject`           | Download an object from an S3 bucket. This permission enables Cortex to retrieve configuration templates, input data, or logs from specified buckets. It is essential for the operation of the outpost and the retrieval of scan results. | Objects in the communication buckets |
| `s3:GetObjectAttributes` | Get object attributes. This allows Cortex to retrieve system metadata and attributes for S3 objects, such as size or modification time, without downloading the entire file. This is useful for checking file status before processing.   | Objects in the communication buckets |
| `s3:ListBucket`          | List bucket contents. This permission allows Cortex to view the objects within specific S3 buckets. It is necessary to identify available input files, logs, or templates that need to be processed.                                      | Communication buckets                |
| `s3:PutObject`           | Upload scan results / artifacts / logs / CF template to S3.                                                                                                                                                                               | Objects in the communication buckets |
