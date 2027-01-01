# Dropbox App Credential detected in code
RuleID: APPSEC_SECRET_38
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-38

## Impact

The Dropbox App Credential (Access Token) allows access to a user's files on Dropbox. Exposure allows an attacker to gain unauthorized access to files, potentially leading to theft, modification, or deletion of sensitive documents.

## How to Fix

[shared B0247]
