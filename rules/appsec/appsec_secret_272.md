# Midtrans API Key detected in code
RuleID: APPSEC_SECRET_272
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-272

## Impact

The Midtrans API Key (Client/Server Key pair) authenticates with the payment gateway. Exposure is an Extremely Critical Risk, granting an attacker access to payment processing capabilities, which could result in fraudulent transactions, theft of funds, and severe data breaches.

## How to Fix

[shared B0251]
