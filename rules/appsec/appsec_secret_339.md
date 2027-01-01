# Datadog Secret detected in code
RuleID: APPSEC_SECRET_339
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-339

## Impact

The Datadog Secret is the primary key for agent data submission. Exposure is a Medium Risk allowing an attacker to poison your monitoring data with noise, making it impossible to distinguish between legitimate traffic spikes and DDoS attacks or other anomalies.

## How to Fix

[shared B0247]
