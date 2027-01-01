# Telegram Bot Token detected in code
RuleID: APPSEC_SECRET_68
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-68

## Impact

The Telegram Bot Token grants full control over the bot's operations. Exposure allows an attacker to hijack the bot, send malicious content, or potentially access sensitive user interaction data.

## How to Fix

[shared B0247]
