# HashiCorp Vault Batch Token detected in code
RuleID: APPSEC_SECRET_318
Sev: HIGH
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-318

## Impact

The HashiCorp Vault Batch Token grants temporary, client-only access to secrets. Exposure is a Critical Risk as it allows an attacker to read secrets accessible by that token, potentially compromising database credentials or other sensitive information.

## How to Fix

[shared B0254]
