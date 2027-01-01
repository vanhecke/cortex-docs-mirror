# Google OAuth2 token detected in code
RuleID: APPSEC_SECRET_285
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-285

## Impact

The Google OAuth2 Token is a long-lived access token granting access to private user data using an API. Exposure is a Critical Risk allowing an attacker to impersonate the user or application and access resources/data tied to the token's scope.

## How to Fix

[shared B0250]
