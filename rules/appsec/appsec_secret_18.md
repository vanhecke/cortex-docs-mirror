# Twilio Access Key detected in code
RuleID: APPSEC_SECRET_18
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-18

## Impact

The Twilio Access Key grants programmatic control over communication services. Exposure is a Critical Risk allowing an attacker to send unauthorized messages, make calls (billing fraud), or access sensitive communication logs.

## How to Fix

[shared B0247]
