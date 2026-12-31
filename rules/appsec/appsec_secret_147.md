# Adobe API ID detected in code
RuleID: APPSEC_SECRET_147
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-147

## Impact

The Adobe API ID (Client ID) is the unique identifier for authentication. Combined with the Client Secret, exposure enables unauthorized API access, compromising the application's identity and control over licensed services or content.

## How to Fix

[shared B0251]
