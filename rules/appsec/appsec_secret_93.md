# PubNub Publish Key detected in code
RuleID: APPSEC_SECRET_93
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-93

## Impact

The PubNub Publish Key is used to send messages. Exposure allows unauthorized publishing of messages and misuse of real-time messaging capabilities.

## How to Fix

[shared B0251]
