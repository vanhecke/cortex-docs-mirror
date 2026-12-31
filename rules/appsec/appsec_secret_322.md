# Google OAuth Refresh token detected in code
RuleID: APPSEC_SECRET_322
Sev: HIGH
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-322

## Impact

The Google OAuth Refresh Token is a long-lived credential used to request new access tokens offline. Exposure is a Critical Risk because unlike short-lived access tokens, this allows an attacker to maintain persistent, invisible access to a user's Google Workspace data (Gmail, Drive, GCP) potentially for months or years.

## How to Fix

[shared B0254]
