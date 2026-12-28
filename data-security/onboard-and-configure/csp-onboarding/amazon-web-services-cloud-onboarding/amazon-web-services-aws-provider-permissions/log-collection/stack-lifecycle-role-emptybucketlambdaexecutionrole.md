---
description: >-
  Review the Amazon Web Services (AWS) permissions that Cortex Data Security
  requests for the Stack Lifecycle Role (EmptyBucketLambdaExecutionRole) in the
  Log Collection capability.
tags:
  - cortex-data-security
---

# Stack Lifecycle Role (EmptyBucketLambdaExecutionRole)

An in-account IAM role used exclusively by an AWS Lambda custom resource that the Cortex Data Security onboarding CloudFormation template provisions to support stack lifecycle operations. Specifically, it empties a Cortex Data Security-provisioned S3 bucket of all objects, object versions, and delete markers so that CloudFormation can delete the bucket during stack teardown.

{% hint style="info" %}
**Note:** This role is not accessible to Cortex Data Security. Cortex Data Security has no trust relationship to it and cannot assume, invoke, or otherwise use it. It is invoked only by the AWS Lambda service inside the customer's own AWS account.
{% endhint %}

|              |                                                                                                                                                                                                                                                                                                       |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Created when | Created automatically by any Cortex Data Security onboarding template that provisions an S3 bucket which must be emptied before deletion. For example: DSPM scan-results buckets, log/CloudTrail buckets, or Automation artifact buckets.                                                             |
| Lifecycle    | Bound 1:1 to the parent CloudFormation stack. The role is removed when the stack is deleted.                                                                                                                                                                                                          |
| Trust        | `sts:AssumeRole` from the AWS Lambda service principal (`lambda.amazonaws.com`) only. No Cortex Data Security principal is listed in the trust policy and no `sts:ExternalId` condition is present, because no external party, including Cortex Data Security, is ever permitted to assume this role. |
