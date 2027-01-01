# GitHub OAuth App Client ID detected in code
RuleID: APPSEC_SECRET_156
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-156

## Impact

The GitHub OAuth App Client ID is the public identifier for your application in the OAuth flow. While not an access credential on its own, its exposure allows an attacker to profile the application and initiate the OAuth authorization flow, providing a critical initial component needed for impersonation and targeted attacks against connected users and repositories.

## How to Fix

[shared B0246]
