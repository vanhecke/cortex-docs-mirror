# New Relic API Service Key detected in code
RuleID: APPSEC_SECRET_337
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-337

## Impact

The New Relic API Service Key allows ingestion and querying of observability data. Exposure is a Medium Risk allowing an attacker to analyze application performance traces (which may inadvertently contain PII) or flood the system with false metrics to mask an ongoing attack.

## How to Fix

[shared B0247]
