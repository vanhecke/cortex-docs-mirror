# AWS Credentials detected in code
RuleID: APPSEC_SECRET_2
Sev: HIGH
Cat: Cloud Service Provider Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-2

## Impact

An AWS Access Key and Secret Key pair grants programmatic access to the entire range of AWS resources available to the associated IAM identity. Exposure allows an attacker to impersonate the IAM user, leading to unauthorized infrastructure modification, data theft from S3 buckets, financial abuse of services, and potential full account compromise. This is a Critical Risk.

## How to Fix

[shared B0252]
