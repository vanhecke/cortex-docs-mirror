# Checkout.com Sandbox API Secret Key detected in code
RuleID: APPSEC_SECRET_356
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-356

## Impact

The Checkout.com Sandbox API Secret Key is for test environments. Exposure is a Medium Risk; while no real money is lost, attackers can use the sandbox to validate stolen credit card numbers (carding) or disrupt your development team's testing workflows.

## How to Fix

[shared B0251]
