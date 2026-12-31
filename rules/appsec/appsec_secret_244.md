# Replicate user access token detected in code
RuleID: APPSEC_SECRET_244
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-244

## Impact

The Replicate user access token grants access to your account and resources (running models, viewing billing). Exposure allows unauthorized users to access your account, run costly models, view billing information, or delete the account.

## How to Fix

[shared B0251]
