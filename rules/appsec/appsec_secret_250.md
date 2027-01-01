# Google OAuth2 secret detected in code
RuleID: APPSEC_SECRET_250
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-250

## Impact

The Google OAuth2 Secret is used to exchange an authorization code for an access token. Exposure is a High Risk allowing an attacker to impersonate the application and request access tokens on behalf of users, granting them access to private user data based on the requested scopes.

## How to Fix

[shared B0250]
