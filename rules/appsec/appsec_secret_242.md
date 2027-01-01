# Plaid access token detected in code
RuleID: APPSEC_SECRET_242
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-242

## Impact

The Plaid access token grants an application access to a user's sensitive financial data (bank accounts, transaction history). Exposure is a Critical Risk leading to unauthorized financial data exfiltration and severe privacy violations.

## How to Fix

[shared B0247]
