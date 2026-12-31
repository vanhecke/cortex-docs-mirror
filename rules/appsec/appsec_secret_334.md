# Gitlab Personal Token detected in code
RuleID: APPSEC_SECRET_334
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-334

## Impact

The GitLab Personal Access Token (PAT) acts as a proxy for a human user. Exposure is a Critical Risk granting an attacker the full permissions of that employee, potentially including code merging, branch deletion, and settings modification, bypassing standard access controls.

## How to Fix

[shared B0250]
