# MariaDB Credentials detected in code
RuleID: APPSEC_SECRET_144
Sev: HIGH
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-144

## Impact

MariaDB Credentials (username/password) grant an attacker unauthorized access to the database. The impact is severe, compromising the confidentiality, integrity, and availability of all data and system functions.

## How to Fix

[shared B0253]
