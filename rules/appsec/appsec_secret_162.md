# FTP User Name detected in code
RuleID: APPSEC_SECRET_162
Sev: LOW
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-162

## Impact

The FTP User Name is a required component for FTP authentication. If the corresponding password is also exposed, an attacker can gain unauthorized access to the server, leading to data manipulation or theft.

## How to Fix

[shared B0249]
