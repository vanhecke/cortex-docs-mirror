# Alibaba Cloud Key detected in code
RuleID: APPSEC_SECRET_23
Sev: HIGH
Cat: Cloud Service Provider Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-23

## Impact

An Alibaba Cloud Key grants programmatic access to cloud resources. Exposure allows an attacker to unauthorizedly manage resources, access Key Management Service (KMS), and potentially exfiltrate sensitive data from storage services, resulting in a Critical Compromise of your cloud environment.

## How to Fix

[shared B0252]
