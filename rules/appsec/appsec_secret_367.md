# Ubidots API Key detected in code
RuleID: APPSEC_SECRET_367
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-367

## Impact

The Ubidots API Key controls Industrial IoT data streams. Exposure is a High Risk allowing an attacker to inject false sensor readings (spoofing data) or send commands to edge devices, potentially disrupting physical industrial processes.

## How to Fix

[shared B0251]
