# Line Messaging OAuth2 Keys detected in code
RuleID: APPSEC_SECRET_176
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-176

## Impact

The Line Messaging OAuth2 Keys (Client ID/Secret) authenticate applications using the OAuth 2.0 flow. Exposure allows hackers to impersonate the application and gain unauthorized access to user accounts and information, resulting in a data breach and severe reputation damage.

## How to Fix

[shared B0250]
