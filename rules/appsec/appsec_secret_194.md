# Django secret key detected in code
RuleID: APPSEC_SECRET_194
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-194

## Impact

The Django Secret Key is a critical, confidential setting used for cryptographic signing, session integrity, and security features within the application. Exposure of this key is Critical, allowing an attacker to forge session cookies (account takeover), decrypt sensitive data, and potentially execute unauthorized operations.

## How to Fix

[shared B0250]
