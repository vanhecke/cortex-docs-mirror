# Sumo Logic Key detected in code
RuleID: APPSEC_SECRET_67
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-67

## Impact

The Sumo Logic Key grants access to log and metric data. Exposure allows an attacker to read sensitive log and metric data and potentially tamper with monitoring configurations and dashboards.

## How to Fix

[shared B0251]
