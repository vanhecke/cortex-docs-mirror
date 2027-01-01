# Zoom API Secrets detected in code
RuleID: APPSEC_SECRET_142
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-142

## Impact

The Zoom API Secret is the confidential credential used to request an Access Token. Exposure allows an attacker to generate an Access Token, granting them the ability to make API requests and modify resources based on the app's scopes.

## How to Fix

[shared B0247]
