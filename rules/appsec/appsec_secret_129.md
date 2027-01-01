# LinkedIn OAuth2 Keys detected in code
RuleID: APPSEC_SECRET_129
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-129

## Impact

The LinkedIn OAuth2 Client ID is the public identifier. Exposure, when paired with the Secret, enables an attacker to impersonate the application and gain unauthorized access to member data based on the app's scopes, compromising user privacy.

## How to Fix

[shared B0250]
