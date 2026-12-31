# PubNub Secret Key detected in code
RuleID: APPSEC_SECRET_257
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-257

## Impact

The PubNub Secret Key is used to sign messages and authenticate write access. Exposure allows an attacker to read, write, and modify data being transmitted over channels, leading to data corruption and unauthorized access.

## How to Fix

[shared B0251]
