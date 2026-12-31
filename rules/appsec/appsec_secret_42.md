# FullStory API Key detected in code
RuleID: APPSEC_SECRET_42
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-42

## Impact

The FullStory API Key grants access to user session replay services. Exposure leads to unauthorized access to user session data, potentially exposing sensitive PII and privacy violations.

## How to Fix

[shared B0251]
