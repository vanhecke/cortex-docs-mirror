# Confluent Key detected in code
RuleID: APPSEC_SECRET_32
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-32

## Impact

The Confluent Key grants access to managed Kafka services. Exposure can lead to unauthorized access to streaming data, data breaches, or misuse of real-time data pipelines (e.g., publishing malicious data).

## How to Fix

[shared B0247]
