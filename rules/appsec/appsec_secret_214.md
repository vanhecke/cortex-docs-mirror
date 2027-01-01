# ODBC connection string detected in code
RuleID: APPSEC_SECRET_214
Sev: MEDIUM
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-214

## Impact

The ODBC Connection String exposes cleartext credentials (UID/PWD). This is a Critical Risk that provides all components for full, unauthenticated database takeover, leading to data breaches and data manipulation.

## How to Fix

[shared B0249]
