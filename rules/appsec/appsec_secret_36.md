# Doppler API Key detected in code
RuleID: APPSEC_SECRET_36
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-36

## Impact

The Doppler API Key grants read and write access to the secrets management service. Exposure is an Extremely Critical Risk, allowing an attacker to read all managed secrets or manipulate configuration, leading to a cascading security failure across the entire infrastructure.

## How to Fix

[shared B0251]
