# Linear Personal API key was detected in code
RuleID: APPSEC_SECRET_331
Sev: HIGH
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-331

## Impact

The Linear Personal API Key grants access to the Linear issue tracking system. Exposure is a High Risk allowing an attacker to exfiltrate product roadmaps, read sensitive feature specs, or gain insights into unpatched security bugs being tracked as tasks.

## How to Fix

[shared B0251]
