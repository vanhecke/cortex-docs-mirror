# Square Access Token detected in code
RuleID: APPSEC_SECRET_101
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-101

## Impact

The Square Access Token grants authenticated access to manage payment processing, inventory, and customer data. Exposure is a Critical Risk that allows an attacker to initiate unauthorized transactions, steal sensitive customer payment or management data, and commit financial fraud.

## How to Fix

[shared B0251]
