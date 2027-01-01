# Mapbox Token detected in code
RuleID: APPSEC_SECRET_91
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-91

## Impact

The Mapbox Token grants access to mapping services. Exposure allows for unauthorized usage of mapping services (billing fraud) and potential misuse of the API.

## How to Fix

[shared B0247]
