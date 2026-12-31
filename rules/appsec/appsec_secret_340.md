# Hashicorp Vault AppRole Authentication detected in code
RuleID: APPSEC_SECRET_340
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-340

## Impact

The HashiCorp Vault AppRole (RoleID/SecretID) is the standard method for machine authentication. Exposure is a Critical Risk enabling an attacker to impersonate a trusted workload and request every secret (DB passwords, API keys) that the specific AppRole is authorized to access.

## How to Fix

[shared B0252]
