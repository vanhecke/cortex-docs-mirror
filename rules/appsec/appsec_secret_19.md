# Hex High Entropy String detected in code
RuleID: APPSEC_SECRET_19
Sev: LOW
Cat: Environment Variables
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-19

## Impact

A Hex High Entropy String indicates the presence of a highly random, unstructured secret (e.g., a token, API key, or password component). Exposure is a High Risk that grants an attacker unauthenticated access to the associated system once the secret's format is identified.

## How to Fix

[shared B0255]
