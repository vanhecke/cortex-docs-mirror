# Base64 Midtrans API Key detected in code
RuleID: APPSEC_SECRET_273
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-273

## Impact

The Base64 Midtrans API Key carries the same Extremely Critical Risk as the plaintext key. The attacker simply decodes the string to gain access to the payment gateway for fraudulent transactions, theft of funds, and data breaches.

## How to Fix

[shared B0251]
