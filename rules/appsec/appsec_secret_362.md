# Llama Cloud API Key detected in code
RuleID: APPSEC_SECRET_362
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-362

## Impact

The Llama Cloud API Key allows access to managed open-source models. Exposure is a High Risk allowing an attacker to utilize your provisioned GPU instances for their own inference tasks, creating a direct financial drain and potential denial of service.

## How to Fix

[shared B0247]
