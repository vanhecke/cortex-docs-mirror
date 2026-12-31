# Scalr API Token detected in code
RuleID: APPSEC_SECRET_76
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-76

## Impact

The Scalr API Token grants access to remote operations backend for Terraform. Exposure can lead to unauthorized infrastructure provisioning, modification, and deletion actions managed by Infrastructure-as-Code.

## How to Fix

[shared B0251]
