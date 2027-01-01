# Redis server password detected in code
RuleID: APPSEC_SECRET_221
Sev: MEDIUM
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-221

## Impact

The Redis Server Password grants an attacker full, unauthorized access to the in-memory data store instance. This can lead to session hijacking, data modification/deletion, and the exfiltration of sensitive in-memory data.

## How to Fix

[shared B0249]
