# OpenAI Project API Key detected in code
RuleID: APPSEC_SECRET_271
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-271

## Impact

The OpenAI Project API Key is a confidential key tied to a specific project. Exposure acts as the "front door" to the system. Attackers can exploit it to consume quotas, trigger billing fraud, and access enterprise data pipelines.

## How to Fix

[shared B0251]
