# MSSQL Credentials detected in code
RuleID: APPSEC_SECRET_281
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-281

## Impact

MSSQL Credentials (username/password) grant a Microsoft SQL Server login. Exposure is a Critical Risk that allows an attacker to gain unauthorized data access, modification, or deletion at the database layer.

## How to Fix

[shared B0249]
