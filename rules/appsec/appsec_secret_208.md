# Zoom SDK keys detected in code
RuleID: APPSEC_SECRET_208
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-208

## Impact

Zoom SDK Keys and Secrets are used to authenticate and initialize SDK-based applications. Exposure allows an attacker to impersonate the application and potentially compromise the security of the account and embedded meetings.

## How to Fix

[shared B0251]
