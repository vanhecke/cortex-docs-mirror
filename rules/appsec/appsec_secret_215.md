# Sauce Labs keys detected in code
RuleID: APPSEC_SECRET_215
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-215

## Impact

The Sauce Labs Key grants the user's privileges in the cloud testing environment. Exposure allows an attacker to start tests or access results from other users' test runs, potentially compromising test data.

## How to Fix

[shared B0251]
