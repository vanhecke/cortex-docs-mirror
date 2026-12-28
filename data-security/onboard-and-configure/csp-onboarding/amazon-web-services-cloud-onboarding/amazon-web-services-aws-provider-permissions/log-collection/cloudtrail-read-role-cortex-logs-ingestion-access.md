---
description: >-
  Review the Amazon Web Services (AWS) permissions that Cortex Data Security
  requests for the CloudTrail Read Role (cortex-logs-ingestion-access) in the
  Log Collection capability.
tags:
  - cortex-data-security
---

# CloudTrail Read Role (cortex-logs-ingestion-access)

The customer-side IAM Role that Cortex Data Security assumes to read CloudTrail log objects.

The attached `CloudTrailReadAccessPolicy` is scoped exclusively to Cortex Data Security-created resources, with no access to any other S3 bucket, SQS queue, or KMS key in the customer's account.

|                  |                                                                                                                                                                                                        |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Created when     | Audit Logs enabled with Automatic collection mode                                                                                                                                                      |
| Trust            | `sts:AssumeRoleWithWebIdentity` from a Cortex Data Security-controlled identity federated through Google's OIDC provider, gated by `accounts.google.com:oaud` and `accounts.google.com:sub` conditions |
| Attached policy  | `CloudTrailReadAccessPolicy`                                                                                                                                                                           |
| Assignment scope | Deployment account only                                                                                                                                                                                |
