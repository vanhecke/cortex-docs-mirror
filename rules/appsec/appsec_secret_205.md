# Thycotic Secret Server credentials detected in code
RuleID: APPSEC_SECRET_205
Sev: HIGH
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-205

## Impact

Thycotic Secret Server Credentials grant access to the Secret Server platform. Exposure leads to a cascading security failure across all managed secrets and infrastructure due to unauthorized access to the vault.

## How to Fix

[shared B0251]
