# Encrypted Private Key detected in code
RuleID: APPSEC_SECRET_224
Sev: MEDIUM
Cat: Encryption Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-224

## Impact

An Encrypted Private Key is a private key protected by a passphrase. Exposure is a High Risk because the passphrase may be weak, compromised, or discoverable. If the passphrase is leaked separately, the attacker gains full authentication and decryption capabilities.

## How to Fix

[shared B0251]
