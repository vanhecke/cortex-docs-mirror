# IBM Cloud IAM Key detected in code
RuleID: APPSEC_SECRET_7
Sev: HIGH
Cat: Cloud Service Provider Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-7

## Impact

An IBM Cloud IAM Key grants programmatic access to manage resources and configurations within the IBM Cloud environment. Exposure allows an attacker to unauthorizedly manage resources, modify configurations, and potentially access sensitive data across various IBM Cloud services.

## How to Fix

[shared B0248]
