# GitHub OAuth App Key detected in code
RuleID: APPSEC_SECRET_155
Sev: HIGH
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-155

## Impact

The GitHub OAuth App Client Secret is a highly sensitive credential used to exchange an authorization code for an access token. Its exposure grants an attacker the ability to fully impersonate the application, leading to unauthorized access to repositories, data theft, and performing actions authorized by connected users. This is a Critical Compromise of application security.

## How to Fix

[shared B0250]
