# Bearer token detected in code
RuleID: APPSEC_SECRET_192
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-192

## Impact

A Bearer Token is an essential, short-lived credential used in token-based authentication schemes. Exposure leads to unauthorized access to API resources for the token's lifetime, enabling sensitive information exposure, unauthorized API calls, and data breaches.

## How to Fix

[shared B0254]
