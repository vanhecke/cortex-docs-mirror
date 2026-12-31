# HashiCorp Vault Recovery token detected in code
RuleID: APPSEC_SECRET_319
Sev: HIGH
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-319

## Impact

The HashiCorp Vault Recovery Token is the ultimate "break-glass" credential, designed solely for emergency unsealing or regenerating root access. Exposure is an Extremely Critical Risk that bypasses all access policies, allowing an attacker to completely own the secrets infrastructure and decrypt every stored credential.

## How to Fix

[shared B0252]
