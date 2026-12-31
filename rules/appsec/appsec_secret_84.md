# PayPal Token Key detected in code
RuleID: APPSEC_SECRET_84
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-84

## Impact

The PayPal Token Key grants access to the PayPal API. Exposure is a Critical Risk that allows an attacker to initiate unauthorized payments, manipulate account settings, and access sensitive financial data.

## How to Fix

[shared B0251]
