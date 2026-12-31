# Pusher Channels Key detected in code
RuleID: APPSEC_SECRET_127
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-127

## Impact

The Pusher Channels Key is the public identifier used to authenticate the application connecting to the real-time messaging service. When combined with the Secret, it allows an attacker to compromise private channels and potentially intercept and manipulate messages.

## How to Fix

[shared B0251]
