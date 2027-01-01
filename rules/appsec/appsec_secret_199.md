# HashiCorp Vault token detected in code
RuleID: APPSEC_SECRET_199
Sev: HIGH
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-199

## Impact

A HashiCorp Vault Token is the primary credential for accessing and managing all secrets stored within the Vault server. Exposure of this token, especially a highly-privileged one, is an Extremely Critical Risk, resulting in a cascading security failure where an attacker gains access to all secrets (e.g., database passwords, other cloud keys) the token is authorized for.

## How to Fix

[shared B0248]
