# Salesforce OAuth2 secret detected in code
RuleID: APPSEC_SECRET_196
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-196

## Impact

The Salesforce OAuth2 Secret is used to exchange an authorization code for an OAuth access token. Exposure is a Critical Risk allowing an attacker to impersonate the application and generate persistent refresh and access tokens, granting unauthorized, persistent access to the account and all associated user data.

## How to Fix

[shared B0254]
