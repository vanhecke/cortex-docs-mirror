# Rails Secret Key Base detected in code
RuleID: APPSEC_SECRET_167
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-167

## Impact

A Rails Secret Key Base is a critical, confidential string used for cryptographic signing, session integrity, cookie hashing, and encryption of sensitive application data. Exposure of this key is Critical, allowing an attacker to forge session cookies (account takeover), decrypt sensitive configurations, and potentially bypass authentication.

## How to Fix

[shared B0250]
