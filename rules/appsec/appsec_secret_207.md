# Zoho OAuth2 keys detected in code
RuleID: APPSEC_SECRET_207
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-207

## Impact

The Zoho OAuth2 Keys (Client ID/Secret) authenticate application integration with Zoho services. Exposure allows malicious actors to gain unauthorized access to the account, leading to data breaches of sensitive data and unauthorized transactions.

## How to Fix

[shared B0250]
