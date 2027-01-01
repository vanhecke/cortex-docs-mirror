# Stripe Access Key detected in code
RuleID: APPSEC_SECRET_17
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-17

## Impact

The Stripe Access Key (Secret API Key) grants unrestricted access to all Stripe API requests. Exposure is an Extremely Critical Risk, allowing an attacker to initiate fraudulent transactions, manipulate billing subscriptions, and potentially exfiltrate sensitive financial and customer data.

## How to Fix

[shared B0247]
