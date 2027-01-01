# Elliptic Curve Private Key Base64 detected in code
RuleID: APPSEC_SECRET_359
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-359

## Impact

The Elliptic Curve Private Key (Base64) is a raw cryptographic secret. Exposure is an Extremely Critical Risk allowing an attacker to sign data or code as your organization. Unlike an API key, this cannot be "revoked" on a server; the public key trust must be destroyed globally.

## How to Fix

[shared B0250]
