# Duo key detected in code
RuleID: APPSEC_SECRET_225
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-225

## Impact

The Duo Key (skey) is a confidential secret used for Multi-Factor Authentication (MFA). If leaked, an attacker could tamper with configuration, potentially disabling the MFA requirement or compromising the two-factor channel for users.

## How to Fix

[shared B0247]
