# New Relic Insights Insert Key detected in code
RuleID: APPSEC_SECRET_279
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-279

## Impact

The New Relic Insights Insert Key is used for ingesting data into New Relic. Exposure allows someone to send arbitrary data to your account, which can pollute monitoring dashboards, disrupt anomaly detection, and compromise data integrity.

## How to Fix

[shared B0251]
