# Sourcegraph access token detected in code
RuleID: APPSEC_SECRET_248
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-248

## Impact

The Sourcegraph Access Token grants programmatic access to your codebase, search history, and code insights. Exposure is a Critical Risk that can lead to massive intellectual property theft and aid in reconnaissance.

## How to Fix

[shared B0251]
