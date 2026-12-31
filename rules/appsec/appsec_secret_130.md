# LinkedIn OAuth2 Secrets detected in code
RuleID: APPSEC_SECRET_130
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-130

## Impact

The LinkedIn OAuth2 Client Secret is the confidential component used for authentication. Exposure is a Critical Risk allowing a malicious actor to impersonate the service and access all resources granted by the OAuth scopes, leading to member data compromise and privacy violations.

## How to Fix

[shared B0254]
