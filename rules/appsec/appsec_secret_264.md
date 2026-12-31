# Dropbox Key token detected in code
RuleID: APPSEC_SECRET_264
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-264

## Impact

The Dropbox Key Token is an Access Token for making API calls to access or manage files. Exposure allows an attacker to gain unauthorized access to the linked account, potentially leading to file theft, modification, or deletion of sensitive documents.

## How to Fix

[shared B0251]
