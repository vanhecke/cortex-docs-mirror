# Artifactory Basic Auth Credentials detected in code
RuleID: APPSEC_SECRET_338
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-338

## Impact

Artifactory Basic Auth Credentials (User/Pass) often belong to service accounts with broad privileges. Exposure is a Critical Risk allowing an attacker to log in to the UI or API, potentially deleting repositories or altering permission targets for other users.

## How to Fix

[shared B0250]
