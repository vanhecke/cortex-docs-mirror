# Private Key detected in code
RuleID: APPSEC_SECRET_13
Sev: MEDIUM
Cat: Encryption Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-13

## Impact

A Private Key (e.g., RSA, EC, SSH) is a foundational cryptographic material used to decrypt data, sign transactions, or establish secure connections. Exposure is a Catastrophic Risk that leads to unauthorized decryption of sensitive information, impersonation of the key owner, and compromise of secure communications.

## How to Fix

[shared B0255]
