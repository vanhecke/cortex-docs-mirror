# Grafana Cloud API Key detected in code
RuleID: APPSEC_SECRET_287
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-287

## Impact

The Grafana Cloud API Key grants programmatic access to hosted monitoring and observability services. Exposure allows an attacker to read or write sensitive data (metrics, logs, traces) to the cloud instance, resulting in data manipulation or service disruption.

## How to Fix

[shared B0247]
