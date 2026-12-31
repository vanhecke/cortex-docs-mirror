# MySQL User Name detected in code
RuleID: APPSEC_SECRET_158
Sev: LOW
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-158

## Impact

The MySQL User Name is a required component of the database credentials. If the corresponding password is also exposed, an attacker can gain unauthorized access and manipulate sensitive data in the database.

## How to Fix

[shared B0253]
