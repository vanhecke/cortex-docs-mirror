# Slack Application secret detected in code
RuleID: APPSEC_SECRET_218
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-218

## Impact

The Slack Application Secret is the Client Secret used in the OAuth negotiation process. Exposure is a High Risk allowing an attacker to impersonate the app, obtain OAuth tokens, and potentially gain access to the data and functionality the app is authorized for within the workspace.

## How to Fix

[shared B0250]
