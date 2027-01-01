# InfluxDB Token detected in code
RuleID: APPSEC_SECRET_278
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-278

## Impact

The InfluxDB Token grants access to store and query time series data. Exposure allows an attacker to ingest data, query data, or manipulate databases, which can disrupt security event monitoring baselines.

## How to Fix

[shared B0249]
