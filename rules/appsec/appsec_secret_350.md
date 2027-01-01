# Azure Event Grid Access Key detected in code
RuleID: APPSEC_SECRET_350
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-350

## Impact

The Azure Event Grid Access Key secures the event delivery pipeline. Exposure is a Medium Risk allowing an attacker to inject spoofed events into the grid, triggering downstream Azure Functions or Logic Apps with malicious payloads designed to corrupt data.

## How to Fix

[shared B0248]
