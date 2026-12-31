# Stripe Webhook Secret detected in code
RuleID: APPSEC_SECRET_166
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-166

## Impact

The Stripe Webhook Secret is used to verify the authenticity of webhook events. Exposure allows unauthorized access and misuse of your Stripe account, including potential manipulation of transactions and financial data.

## How to Fix

[shared B0251]
