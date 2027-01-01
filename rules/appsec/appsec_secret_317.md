# Google OAuth2 ID detected in code
RuleID: APPSEC_SECRET_317
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-317

## Impact

The Google OAuth2 ID (Client ID) is the public identifier. If the corresponding Google OAuth2 Secret is compromised, the exposed ID provides the necessary identifier for an attacker to impersonate the application and request access tokens on behalf of users.

## How to Fix

[shared B0250]
