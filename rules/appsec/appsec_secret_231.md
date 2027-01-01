# Razorpay API key detected in code
RuleID: APPSEC_SECRET_231
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-231

## Impact

The Razorpay API key authenticates API requests to the payment services. Exposure is an Extremely Critical Risk, allowing malicious actors to gain unauthorized access to your payment gateway, resulting in fraudulent transactions, theft of funds, and data breaches of customer financial information.

## How to Fix

[shared B0247]
