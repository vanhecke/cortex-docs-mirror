# Akamai API client token detected in code
RuleID: APPSEC_SECRET_213
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-213

## Impact

The Akamai API Client Token is the public identifier component used to identify the service interacting with the Akamai platform. Its exposure aids an attacker in reconnaissance and targeting the account, providing a necessary component to compromise the paired Client Secret and manipulate CDN configurations or WAF policies.

## How to Fix

[shared B0248]
