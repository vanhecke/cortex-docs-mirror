# Facebook Access Token detected in code
RuleID: APPSEC_SECRET_172
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-172

## Impact

The Facebook Access Token identifies a user, app, or Page, used to make Graph API calls. Leaked tokens allow an attacker to impersonate the user/app and execute unauthorized actions, leading to unauthorized access and data leaks.

## How to Fix

[shared B0247]
