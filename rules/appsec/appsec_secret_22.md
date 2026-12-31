# Algolia Key detected in code
RuleID: APPSEC_SECRET_22
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-22

## Impact

The Algolia Key grants programmatic access to search services and index settings. Exposure can lead to unauthorized search operations, index data manipulation, and potential data exfiltration.

## How to Fix

[shared B0251]
