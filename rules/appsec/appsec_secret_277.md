# ASPNet Decryption Key detected in code
RuleID: APPSEC_SECRET_277
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-277

## Impact

The ASPNet Decryption Key is a confidential cryptographic key used for decrypting sensitive application data (ViewState, PII). Compromise of this key is a Critical Risk that allows an attacker to decrypt sensitive information that the application intended to protect, exposing PII and proprietary data.

## How to Fix

[shared B0251]
