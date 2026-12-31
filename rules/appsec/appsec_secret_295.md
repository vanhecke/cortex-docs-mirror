# Azure App Configuration Connection String detected in code
RuleID: APPSEC_SECRET_295
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-295

## Impact

The Azure App Configuration Connection String contains all necessary credentials for full access to the application configuration store. Exposure grants an attacker unauthorized access to application configuration, feature flags, and potentially sensitive references to external secrets, which can lead to application malfunction or privilege escalation.

## How to Fix

[shared B0252]
