# JSON Web Token detected in code
RuleID: APPSEC_SECRET_9
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-9

## Impact

JSON Web Tokens (JWTs) are used for authentication and authorization. Exposure allows an attacker to impersonate the user or service for the token's lifetime, potentially leading to unauthorized access, data breaches, or privilege escalation.

## How to Fix

[shared B0250]
