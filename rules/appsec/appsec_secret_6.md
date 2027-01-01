# Base64 High Entropy String detected in code
RuleID: APPSEC_SECRET_6
Sev: LOW
Cat: Environment Variables
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-6

## Impact

A Base64 High Entropy String (often a token or key) indicates a highly random, sensitive secret that has been trivially encoded. Exposure is a High Risk that grants an attacker unauthenticated access to the associated system once the string is decoded and its format identified.

## How to Fix

[shared B0251]
