# PubNub Subscription Key detected in code
RuleID: APPSEC_SECRET_92
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-92

## Impact

The PubNub Subscription Key is used to receive messages. Exposure allows unauthorized usage of real-time messaging services and exposure of messaging data.

## How to Fix

[shared B0251]
