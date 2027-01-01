# PGP Private Key detected in code
RuleID: APPSEC_SECRET_232
Sev: MEDIUM
Cat: Encryption Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-232

## Impact

The PGP Private Key is used to decrypt messages and digitally sign messages or files. Exposure is a Catastrophic Risk that allows an attacker to decrypt sensitive information, impersonate the key owner by forging digital signatures, and compromise the confidentiality and integrity of data.

## How to Fix

[shared B0251]
