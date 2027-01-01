# Salesforce OAuth2 ID detected in code
RuleID: APPSEC_SECRET_195
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-195

## Impact

The Salesforce OAuth2 ID (Client ID) is the public identifier. Its exposure is necessary for an attacker to complete the OAuth flow. When combined with a leaked secret, it enables the attacker to impersonate the application and obtain access tokens.

## How to Fix

[shared B0250]
