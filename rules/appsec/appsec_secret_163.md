# FTP Password detected in code
RuleID: APPSEC_SECRET_163
Sev: HIGH
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-163

## Impact

The FTP Password grants High Risk access to the FTP server. Exposure grants unauthorized access to the server, allowing an attacker to compromise file systems and steal proprietary business data.

## How to Fix

[shared B0249]
