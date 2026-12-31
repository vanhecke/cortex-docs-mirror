# Discord Token detected in code
RuleID: APPSEC_SECRET_35
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-35

## Impact

The Discord Token provides full access to the linked user account. Exposure allows an attacker to impersonate the user, perform unauthorized actions, send messages, and exfiltrate sensitive data from the account.

## How to Fix

[shared B0251]
