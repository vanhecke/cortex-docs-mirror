# Basic Auth Credential detected in code
RuleID: APPSEC_SECRET_4
Sev: MEDIUM
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-4

## Impact

Basic Authentication Credentials (Base64 encoded username:password) are trivially decoded to cleartext. This is a Critical Risk granting an attacker unauthorized access to sensitive systems or data protected by the Basic Auth scheme.

## How to Fix

[shared B0254]
