# Twitter access keys detected in code
RuleID: APPSEC_SECRET_233
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-233

## Impact

Twitter Access Keys grant an application access to the API on behalf of a user. Exposure can lead to account takeover, posting malicious content, accessing private messages, and significant reputation damage.

## How to Fix

[shared B0247]
