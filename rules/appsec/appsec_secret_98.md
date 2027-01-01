# Flutterwave API Key detected in code
RuleID: APPSEC_SECRET_98
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-98

## Impact

The Flutterwave API Key grants programmatic access to payment services. Exposure is an Extremely Critical Risk allowing an attacker to initiate unauthorized transactions, access sensitive payment information, and cause significant financial loss and compliance penalties.

## How to Fix

[shared B0247]
