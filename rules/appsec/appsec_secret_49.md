# HubSpot API Key detected in code
RuleID: APPSEC_SECRET_49
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-49

## Impact

The HubSpot API Key grants API access to the account's customer data. Exposure leads to a data breach of sensitive customer and sales information and allows for the unauthorized manipulation of account settings.

## How to Fix

[shared B0251]
