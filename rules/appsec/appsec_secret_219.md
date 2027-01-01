# Slack Application ID detected in code
RuleID: APPSEC_SECRET_219
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-219

## Impact

The Slack Application ID is the Client ID. If the Client Secret is compromised, the exposed ID is the necessary identifier for an attacker to complete the OAuth flow and successfully impersonate the application.

## How to Fix

[shared B0250]
