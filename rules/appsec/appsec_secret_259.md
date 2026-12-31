# New Relic Agent Token detected in code
RuleID: APPSEC_SECRET_259
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-259

## Impact

The New Relic Agent Token is used to report data into New Relic. Exposure allows an attacker to send arbitrary data to your account, which can pollute monitoring dashboards, disrupt anomaly detection, or inflate billing costs.

## How to Fix

[shared B0251]
