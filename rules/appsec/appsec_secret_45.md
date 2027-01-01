# Google API Key detected in code
RuleID: APPSEC_SECRET_45
Sev: HIGH
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-45

## Impact

The Google API Key is used for accessing public data and associating requests with a project for billing. Exposure can lead to unauthorized API usage and unexpected billing charges on your account.

## How to Fix

[shared B0247]
