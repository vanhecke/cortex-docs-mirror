# Vault Unseal Key detected in code
RuleID: APPSEC_SECRET_71
Sev: LOW
Cat: Encryption Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-71

## Impact

A Vault Unseal Key is a cryptographic share of the master key required to unlock the Vault server. Leakage of this share is an Extremely Critical Risk, as an attacker who gathers enough shares can Unseal the Vault, effectively gaining complete access to all secrets stored within the entire system.

## How to Fix

[shared B0252]
