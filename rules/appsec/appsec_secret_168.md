# Salesforce Refresh Token detected in code
RuleID: APPSEC_SECRET_168
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-168

## Impact

The Salesforce Refresh Token is a critical, long-lived credential used for obtaining new access tokens without user login. Exposure leads to persistent, unauthorized access to Salesforce APIs, potentially compromising sensitive business data and disrupting operations indefinitely.

## How to Fix

[shared B0254]
