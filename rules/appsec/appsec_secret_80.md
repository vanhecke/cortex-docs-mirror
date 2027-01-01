# Random High Entropy String detected in code
RuleID: APPSEC_SECRET_80
Sev: LOW
Cat: Environment Variables
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-80

## Impact

A Random High Entropy String indicates the presence of a highly random, unstructured secret that does not conform to common vendor patterns. Exposure is a High Risk that grants an attacker unauthenticated access to the associated system once the secret's format is identified.

## How to Fix

[shared B0251]
