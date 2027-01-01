# MSSQL Connection String detected in code
RuleID: APPSEC_SECRET_282
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-282

## Impact

The MSSQL Connection String exposes cleartext user credentials (UID/PWD). This is a Catastrophic Risk providing an attacker with all components needed for a full, unauthenticated database takeover.

## How to Fix

[shared B0249]
