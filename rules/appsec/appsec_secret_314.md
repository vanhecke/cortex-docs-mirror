# Dropbox Access Token detected in code
RuleID: APPSEC_SECRET_314
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-314

## Impact

The Dropbox Access Token allows API calls to access or manage files on a linked account. Exposure allows an attacker to gain unauthorized access to the linked account, potentially leading to file theft, modification, or deletion of sensitive documents.

## How to Fix

[shared B0250]
