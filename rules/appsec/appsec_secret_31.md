# Coinbase Key detected in code
RuleID: APPSEC_SECRET_31
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-31

## Impact

The Coinbase Key grants programmatic access to a cryptocurrency exchange account. Exposure is an Extremely Critical Risk, allowing an attacker to initiate unauthorized crypto transactions, transfer funds, and cause direct, irreversible financial loss.

## How to Fix

[shared B0247]
