# MySQL Password detected in code
RuleID: APPSEC_SECRET_159
Sev: HIGH
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-159

## Impact

The MySQL Password grants Critical Risk access to the database. Exposure allows an attacker to access, modify, or delete sensitive data, leading to potential data breaches and data integrity loss.

## How to Fix

[shared B0253]
