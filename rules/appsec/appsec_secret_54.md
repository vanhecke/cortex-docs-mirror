# New Relic Key detected in code
RuleID: APPSEC_SECRET_54
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-54

## Impact

The New Relic Key (User Key) is tied to a specific user for querying data and managing configurations. Exposure allows unauthorized parties to view your data and make changes to your account across multiple accounts the user has access to.

## How to Fix

[shared B0247]
