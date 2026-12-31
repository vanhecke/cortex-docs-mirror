# New Relic Insights Query Key detected in code
RuleID: APPSEC_SECRET_275
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-275

## Impact

The New Relic Insights Query Key grants read-only access to all Insights data. Exposure grants an unauthorized party access to sensitive business metrics and application performance details, which attackers can use for reconnaissance.

## How to Fix

[shared B0251]
