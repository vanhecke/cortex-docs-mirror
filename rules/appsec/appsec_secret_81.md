# Braintree Payments Key detected in code
RuleID: APPSEC_SECRET_81
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-81

## Impact

The Braintree Payments Key grants programmatic access to the payment gateway. Exposure is an Extremely Critical Risk, allowing unauthorized parties to initiate fraudulent transactions, access sensitive payment information, and cause significant financial loss and compliance penalties.

## How to Fix

[shared B0251]
