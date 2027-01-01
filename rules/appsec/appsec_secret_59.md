# Postman API Key detected in code
RuleID: APPSEC_SECRET_59
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-59

## Impact

The Postman API Key grants access to collections and environments. Exposure allows an attacker to access sensitive API data, modify stored API requests, or run unauthorized API operations.

## How to Fix

[shared B0247]
