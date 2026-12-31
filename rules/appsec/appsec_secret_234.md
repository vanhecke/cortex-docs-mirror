# Base64 basic authentication detected in code
RuleID: APPSEC_SECRET_234
Sev: MEDIUM
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-234

## Impact

Base64 Basic Authentication Credentials (username:password) are trivially decoded to cleartext. This is a Critical Risk granting an attacker unauthorized access to sensitive systems or data protected by the Basic Auth scheme.

## How to Fix

[shared B0254]
