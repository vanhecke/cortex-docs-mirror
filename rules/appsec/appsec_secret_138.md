# Zoom API JWT Keys detected in code
RuleID: APPSEC_SECRET_138
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-138

## Impact

The Zoom API JWT Keys (Key/ID component) aid an attacker in generating a JWT for server-to-server authentication. Exposure, when paired with the Secret, grants account-level access and the ability to manipulate sensitive data within the platform.

## How to Fix

[shared B0247]
