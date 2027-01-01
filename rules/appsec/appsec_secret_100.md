# Checkout.com API Key detected in code
RuleID: APPSEC_SECRET_100
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-100

## Impact

The Checkout.com API Key grants access to payment processing services. Exposure, especially of the Secret Key, is an Extremely Critical Risk, allowing an attacker to initiate fraudulent transactions, potentially access sensitive payment information, and cause severe financial loss and compliance violations.

## How to Fix

[shared B0247]
