# OpenAI Project API Key V2 detected in code
RuleID: APPSEC_SECRET_363
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-363

## Impact

The OpenAI Project API Key V2 is a scoped credential for specific AI projects. Exposure is a High Risk allowing an attacker to consume the budget allocated to that specific project, but the impact is limited compared to a User API Key if scopes are set correctly.

## How to Fix

[shared B0247]
