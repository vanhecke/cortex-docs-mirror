# Okta Token detected in code
RuleID: APPSEC_SECRET_56
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-56

## Impact

The Okta Token grants access to the Okta API on behalf of the user who created it. Exposure can lead to unauthorized user management, authentication bypasses, and compromise of the identity platform.

## How to Fix

[shared B0247]
