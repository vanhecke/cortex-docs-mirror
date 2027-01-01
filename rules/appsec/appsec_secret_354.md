# IBM API Connect credentials detected in code
RuleID: APPSEC_SECRET_354
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-354

## Impact

The IBM API Connect credential authenticates to the API Gateway management layer. Exposure is a High Risk allowing an attacker to modify API definitions, change rate limits, or access backend services that rely on the gateway for security enforcement.

## How to Fix

[shared B0248]
