# Slack signing secret detected in code
RuleID: APPSEC_SECRET_222
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-222

## Impact

The Slack Signing Secret is used to verify that incoming requests are authentically from Slack. Exposure allows an attacker to spoof requests from Slack, enabling them to trigger undesirable app functionality or potentially gain access to other tokens.

## How to Fix

[shared B0254]
