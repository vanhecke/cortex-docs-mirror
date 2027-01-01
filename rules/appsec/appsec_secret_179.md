# Authentication Tuple detected in code
RuleID: APPSEC_SECRET_179
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-179

## Impact

An Authentication Tuple provides all necessary credential components in a single string. Exposure grants an attacker complete, unauthenticated takeover of a target service (database, API, or service endpoint). This is Severe Sensitive Data Exposure.

## How to Fix

[shared B0250]
