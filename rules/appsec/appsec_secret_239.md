# Fernet key detected in code
RuleID: APPSEC_SECRET_239
Sev: MEDIUM
Cat: Encryption Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-239

## Impact

The Fernet Key is a symmetric encryption key. Exposure is a Catastrophic Risk. An attacker who gains access to the key can decrypt all messages encrypted with it and forge arbitrary messages that pass authentication, leading to widespread data and integrity loss.

## How to Fix

[shared B0251]
