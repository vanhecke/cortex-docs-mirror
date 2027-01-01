# Square OAuth Secret detected in code
RuleID: APPSEC_SECRET_16
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-16

## Impact

The Square OAuth Secret is used to obtain permission to manage seller account resources. Exposure is a Critical Risk that allows an attacker to initiate unauthorized transactions, steal sensitive customer payment or management data, and commit financial fraud.

## How to Fix

[shared B0247]
