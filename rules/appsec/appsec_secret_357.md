# Contributed Systems Sidekiq API Key detected in code
RuleID: APPSEC_SECRET_357
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-357

## Impact

The Sidekiq API Key (Contributed Systems) protects the Ruby background job dashboard. Exposure is a High Risk allowing an attacker to view job queues (often containing PII in arguments), kill critical jobs, or retry failed jobs that may have side effects.

## How to Fix

[shared B0251]
