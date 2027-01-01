# Firebase Cloud Messaging API key detected in code
RuleID: APPSEC_SECRET_88
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-88

## Impact

The Firebase Cloud Messaging API key authorizes server-to-server communication for sending messages. Exposure can lead to unauthorized messaging and misuse of the notification services.

## How to Fix

[shared B0247]
