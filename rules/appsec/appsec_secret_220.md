# Grafana service account token detected in code
RuleID: APPSEC_SECRET_220
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-220

## Impact

The Grafana Service Account Token grants authenticated access to dashboards and data sources. Exposure allows an attacker to read sensitive monitoring data (metrics/logs), compromise data integrity by injecting false data, or gain insights into infrastructure topology for reconnaissance.

## How to Fix

[shared B0247]
