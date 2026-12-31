# VISA Basic Authentication Credentials detected in code
RuleID: APPSEC_SECRET_270
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-270

## Impact

VISA Basic Authentication Credentials (username/password) grant access to highly sensitive financial APIs. Exposure allows an attacker to bypass authorization and potentially perform unauthorized financial or business operations within the payment network.

## How to Fix

[shared B0251]
