# Slack Token detected in code
RuleID: APPSEC_SECRET_14
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-14

## Impact

The Slack Token grants authentication for API requests to a Slack workspace. Exposure allows an attacker to send messages, access private channels, retrieve user information, or potentially exfiltrate sensitive workspace data.

## How to Fix

[shared B0247]
