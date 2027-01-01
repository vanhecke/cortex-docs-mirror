# Okta OAuth 2.0 Client Credentials with Host detected in code
RuleID: APPSEC_SECRET_361
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-361

## Impact

The Okta OAuth 2.0 Client Credential is the "password" for a specific application in your SSO flow. Exposure is a Critical Risk allowing an attacker to mint valid access tokens for that application, bypassing user authentication to access downstream APIs.

## How to Fix

[shared B0250]
