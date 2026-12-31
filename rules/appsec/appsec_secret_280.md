# Prefixed New Relic Insights Insert Key detected in code
RuleID: APPSEC_SECRET_280
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-280

## Impact

The Prefixed New Relic Insights Insert Key is used for ingesting data. Exposure allows an unauthorized party to send arbitrary data to the servers, which can pollute monitoring data and compromise telemetry integrity.

## How to Fix

[shared B0251]
