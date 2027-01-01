# PayPal Token ID detected in code
RuleID: APPSEC_SECRET_83
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-83

## Impact

The PayPal Token ID grants access to the PayPal API. Exposure is a Critical Risk that allows an attacker to initiate unauthorized payments, manipulate account settings, and access sensitive financial data.

## How to Fix

[shared B0247]
