# Slack Configuration Refresh Token detected in code
RuleID: APPSEC_SECRET_306
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-306

## Impact

The Slack Configuration Refresh Token is used to renew access tokens for an application. Exposure grants an attacker continuous, persistent access to the app's functionality and the data it is authorized to see, enabling long-term impersonation.

## How to Fix

[shared B0254]
