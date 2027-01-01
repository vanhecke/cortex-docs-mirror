# Gemfury access token detected in code
RuleID: APPSEC_SECRET_206
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-206

## Impact

The Gemfury Access Token grants full access to a hosted package repository. Exposure risks unauthorized package publishing, code theft, or a supply chain attack by pushing malicious packages.

## How to Fix

[shared B0247]
