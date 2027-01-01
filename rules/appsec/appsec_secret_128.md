# Pusher Channels Secret detected in code
RuleID: APPSEC_SECRET_128
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-128

## Impact

The Pusher Channels Secret is the confidential secret used for full authentication and authorization. Exposure can lead to unauthorized access to sensitive data on channels, data corruption, and potential financial loss or reputation damage.

## How to Fix

[shared B0247]
