# Slack app token detected in code
RuleID: APPSEC_SECRET_230
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-230

## Impact

The Slack App Token is a long-lived token issued to an application. A leaked token grants an attacker the ability to impersonate the app and access or manipulate the functionality/data granted by the token's scopes.

## How to Fix

[shared B0250]
