# DB2 Credentials detected in code
RuleID: APPSEC_SECRET_149
Sev: HIGH
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-149

## Impact

IBM DB2 Credentials grant an attacker unauthorized access to the database instance. Unauthorized access enables data exfiltration, modification, or deletion, compromising entire datasets and leading to severe penalties.

## How to Fix

[shared B0253]
