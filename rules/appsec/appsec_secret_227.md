# Slack application credentials detected in code
RuleID: APPSEC_SECRET_227
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-227

## Impact

Slack Application Credentials (generic combination of sensitive keys/tokens) lead to unauthorized access, credential leakage, and potential ability for the attacker to bypass authorization across all integrated apps.

## How to Fix

[shared B0250]
