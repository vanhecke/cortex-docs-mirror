# PayPal OAuth2 Keys detected in code
RuleID: APPSEC_SECRET_365
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-365

## Impact

The PayPal OAuth2 Key allows an app to act on behalf of a PayPal account. Exposure is an Extremely Critical Risk allowing an attacker to initiate payouts, issue refunds to their own accounts, or view sensitive transaction histories involving real money.

## How to Fix

[shared B0251]
