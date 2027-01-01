# Azure API Management Subscription Key detected in code
RuleID: APPSEC_SECRET_294
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-294

## Impact

The Azure API Management Subscription Key is used by subscribers to call APIs. Exposure leads to unauthorized API access, potentially bypassing rate limits or exfiltrating data from the API backend.

## How to Fix

[shared B0247]
