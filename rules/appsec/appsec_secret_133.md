# Webex App Keys detected in code
RuleID: APPSEC_SECRET_133
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-133

## Impact

The Webex App Key (Client ID) is the public identifier. Exposure, along with the secret, compromises confidentiality of user-generated content and enables unauthorized access to key Webex services.

## How to Fix

[shared B0254]
