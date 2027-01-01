# Grafana Token detected in code
RuleID: APPSEC_SECRET_46
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-46

## Impact

The Grafana API Key grants authenticated access to dashboards and data sources. Exposure allows an attacker to read sensitive monitoring data (metrics/logs), compromise data integrity by injecting false data, or gain insights into infrastructure topology for reconnaissance.

## How to Fix

[shared B0247]
