---
description: >-
  Review the Amazon Web Services (AWS) permissions that Cortex Data Security
  requests for the Bucket Cleanup Policy (EmptyS3BucketPolicy) in the Log
  Collection capability.
tags:
  - cortex-data-security
---

# Bucket Cleanup Policy (EmptyS3BucketPolicy)

**Attached to `EmptyBucketLambdaExecutionRole`**

A customer-managed policy that grants the cleanup Lambda the S3 list/delete permissions needed to empty the CloudTrail logs bucket on stack deletion.

|                  |                                                              |
| ---------------- | ------------------------------------------------------------ |
| Created when     | Audit Logs enabled.                                          |
| Attached to      | `EmptyBucketLambdaExecutionRole`                             |
| Resource scoping | Cortex Data Security-created CloudTrail logs S3 bucket only. |
| Lifecycle        | Exercised only on stack deletion.                            |

**`EmptyS3BucketPolicy` permissions:**

| Permission             | Purpose                                                                                                                                                                                                                                                                                                             | Scope                                                                                                                                                                             |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| s3:DeleteObject        | Delete an object from an S3 bucket. Cortex Data Security uses this permission to remove temporary scan artifacts after scanning and processing is complete.                                                                                                                                                         | The Cortex Data Security-created CloudTrail logs bucket only: `arn:aws:s3:::cortex-ct-logs-<account-id>-<tenant-id>` and `arn:aws:s3:::cortex-ct-logs-<account-id>-<tenant-id>/*` |
| s3:DeleteObjectVersion | Delete a specific, version-controlled instance of an object from an S3 bucket. Cortex Data Security uses this permission to permanently remove older or duplicated versions of temporary scan artifacts, preventing unnecessary storage costs and ensuring the S3 bucket is completely emptied upon stack deletion. | The Cortex Data Security-created CloudTrail logs bucket only: `arn:aws:s3:::cortex-ct-logs-<account-id>-<tenant-id>` and `arn:aws:s3:::cortex-ct-logs-<account-id>-<tenant-id>/*` |
| s3:ListBucket          | List the contents of the CloudTrail logs S3 bucket. Cortex Data Security uses this to discover available log files for ingestion, enabling continuous and complete security monitoring of AWS environments.                                                                                                         | The Cortex Data Security-created CloudTrail logs bucket only: `arn:aws:s3:::cortex-ct-logs-<account-id>-<tenant-id>` and `arn:aws:s3:::cortex-ct-logs-<account-id>-<tenant-id>/*` |
