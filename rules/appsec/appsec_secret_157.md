# LDAP Credentials detected in code
RuleID: APPSEC_SECRET_157
Sev: MEDIUM
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-157

## Impact

LDAP Credentials (username/password) grant authentication access to the directory service. Exposure allows an attacker to gain unauthorized access and data leakage of sensitive organizational directory information and user attributes.

## How to Fix

[shared B0249]
