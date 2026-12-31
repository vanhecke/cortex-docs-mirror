# Base64 AWS IAM Secret Key detected in code
RuleID: APPSEC_SECRET_229
Sev: HIGH
Cat: Cloud Service Provider Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-229

## Impact

A Base64 encoded AWS IAM Secret Key is the confidential credential component used for programmatic access to AWS resources. Exposure allows an attacker to impersonate the IAM user, leading to unauthorized infrastructure modification, data theft, or financial abuse across the AWS account. (The Base64 encoding offers no security benefit and is treated as plaintext exposure). This is a Critical Risk.

## How to Fix

[shared B0252]
