# Intercom Access Token detected in code
RuleID: APPSEC_SECRET_50
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-50

## Impact

The Intercom Access Token grants access to customer communications and data. Exposure allows for potential misuse or exposure of customer communications and exfiltration of sensitive data.

## How to Fix

[shared B0251]
