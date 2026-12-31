# Braintree Access Token detected in code
RuleID: APPSEC_SECRET_78
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-78

## Impact

The Braintree Access Token grants programmatic access to the payment gateway. Exposure is an Extremely Critical Risk, allowing unauthorized parties to initiate fraudulent transactions, access sensitive payment information, and cause significant financial loss and compliance penalties.

## How to Fix

[shared B0251]
