# Gitlab Trigger Token detected in code
RuleID: APPSEC_SECRET_344
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-344

## Impact

The GitLab Trigger Token is a limited-scope token used solely to start CI pipelines. Exposure is a Medium Risk allowing an attacker to spam pipeline executions, consuming shared runner minutes and potentially blocking legitimate deployments via resource exhaustion.

## How to Fix

[shared B0250]
