# Redis Credentials detected in code
RuleID: APPSEC_SECRET_151
Sev: HIGH
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-151

## Impact

Redis Credentials grant an attacker full access to the in-memory data store instance. This leads to session hijacking, data modification/deletion, and the exfiltration of sensitive in-memory data.

## How to Fix

[shared B0249]
