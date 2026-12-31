# Discord OAuth2 secret detected in code
RuleID: APPSEC_SECRET_246
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-246

## Impact

The Discord OAuth2 Secret is the Client Secret. Exposure is a Critical Risk allowing attackers to impersonate the app, intercept the OAuth flow, and gain access to all resources granted by that token.

## How to Fix

[shared B0254]
