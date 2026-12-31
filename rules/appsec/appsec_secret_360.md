# Elliptic Curve Private Key detected in code
RuleID: APPSEC_SECRET_360
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-360

## Impact

The Elliptic Curve Private Key is a standard format cryptographic secret. Exposure is an Extremely Critical Risk allowing an attacker to decrypt secure communications intended for the key owner or impersonate the identity associated with the key pair.

## How to Fix

[shared B0254]
