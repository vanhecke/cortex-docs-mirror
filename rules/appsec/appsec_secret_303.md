# EasyPost API Key detected in code
RuleID: APPSEC_SECRET_303
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-303

## Impact

The EasyPost API Key grants programmatic access to shipping and logistics services. Exposure allows an attacker to unauthorizedly use the API (billing fraud), manipulate shipping labels, or access sensitive logistics data.

## How to Fix

[shared B0251]
