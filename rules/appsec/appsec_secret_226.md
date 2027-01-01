# Slack bot token detected in code
RuleID: APPSEC_SECRET_226
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-226

## Impact

The Slack Bot Token grants access to the Slack workspace on behalf of the bot. Exposure allows unauthorized individuals to impersonate the bot, including sending messages, accessing files, and manipulating channel management.

## How to Fix

[shared B0250]
