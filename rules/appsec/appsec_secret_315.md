# PostgreSQL Connection String detected in code
RuleID: APPSEC_SECRET_315
Sev: HIGH
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-315

## Impact

The PostgreSQL Connection String exposes cleartext user credentials. Exposure provides an attacker with direct access to sensitive data, compromising the confidentiality and integrity of the database.

## How to Fix

[shared B0253]
