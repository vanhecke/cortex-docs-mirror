---
description: >-
  Review the Amazon Web Services (AWS) permissions that Cortex Data Security
  requests for the CloudTrail Read Policy (CloudTrailReadAccessPolicy) in the
  Log Collection capability.
tags:
  - cortex-data-security
---

# CloudTrail Read Policy (CloudTrailReadAccessPolicy)

**Attached to `cortex-logs-ingestion-access`.**

A customer-managed policy that grants Cortex Data Security read access to the CloudTrail logs S3 bucket, the SQS notification queue, and the KMS key used to encrypt them.

|                    |                                                                                                                                                                                               |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Created when       | Audit Logs enabled with Automatic collection mode.                                                                                                                                            |
| Attached to        | `cortex-logs-ingestion-access`                                                                                                                                                                |
| Read/write profile | Read-only                                                                                                                                                                                     |
| Resource scoping   | Exclusively Cortex Data Security-created resources (S3 logs bucket, SQS notification queue, KMS key), with no access to any other S3 bucket, SQS queue, or KMS key in the customer's account. |

**`CloudTrailReadAccessPolicy` permissions:**

| Permission                  | Purpose                                                                                                                                                                                                                                                                                  | Scope                                                                                                                                       |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| kms:Decrypt                 | Decrypt the encrypted log files stored in the Cortex Data Security log bucket. Cortex Data Security uses a dedicated, Cortex Data Security-created encryption resource that is scoped exclusively to the Cortex Data Security log bucket and can't be used to decrypt any customer data. | The Cortex Data Security-created CloudTrail KMS key only: `arn:aws:kms:<region>:<account-id>:key/<CloudTrailKMSKey>`                        |
| s3:GetObject                | Download a CloudTrail log file after AWS notifies Cortex Data Security that it has been written. This permission is scoped to the Cortex Data Security-created log bucket only.                                                                                                          | Objects in the Cortex Data Security-created log bucket only: `arn:aws:s3:::cortex-ct-logs-<account-id>-<tenant-id>/*`                       |
| s3:ListBucket               | View the list of log files in the Cortex Data Security-created log bucket. AWS requires this permission alongside s3:GetObject for downloads to succeed, and it is scoped to the Cortex Data Security-created log bucket only.                                                           | The Cortex Data Security-created log bucket only: `arn:aws:s3:::cortex-ct-logs-<account-id>-<tenant-id>`                                    |
| sqs:ChangeMessageVisibility | Briefly extend the processing lock on large log files so that AWS doesn't resend the notification before ingestion completes. This permission is scoped to the Cortex Data Security-created queue only.                                                                                  | The Cortex Data Security-created notification queue only: `arn:aws:sqs:<region>:<account-id>:cortex-ct-logs-queue-<account-id>-<tenant-id>` |
| sqs:DeleteMessage           | Remove a notification from the queue after successful ingestion so that the same log file is not processed twice. This permission is scoped to the Cortex Data Security-created queue only.                                                                                              | The Cortex Data Security-created notification queue only: `arn:aws:sqs:<region>:<account-id>:cortex-ct-logs-queue-<account-id>-<tenant-id>` |
| sqs:GetQueueAttributes      | Check the pending notification count to support backlog tracking and queue health monitoring. This read-only permission is scoped to the Cortex Data Security-created queue only.                                                                                                        | The Cortex Data Security-created notification queue only: `arn:aws:sqs:<region>:<account-id>:cortex-ct-logs-queue-<account-id>-<tenant-id>` |
| sqs:ReceiveMessage          | Read "new log file is ready" notifications from the Cortex Data Security-created queue to trigger log ingestion. This permission is scoped to the Cortex Data Security-created queue only.                                                                                               | The Cortex Data Security-created notification queue only: `arn:aws:sqs:<region>:<account-id>:cortex-ct-logs-queue-<account-id>-<tenant-id>` |
