# FTP Credentials Assignment detected in code
RuleID: APPSEC_SECRET_310
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-310

## Impact

The FTP Credentials Assignment exposes cleartext credentials (username/password) for an FTP server. Exposure grants unauthorized access to the FTP server, allowing an attacker to compromise file systems, steal proprietary business data, or compromise the entire network infrastructure.

## How to Fix

[shared B0251]
