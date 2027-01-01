# Zoom API Keys detected in code
RuleID: APPSEC_SECRET_141
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-141

## Impact

The Zoom API Key (Client ID) is the public identifier. If the corresponding Client Secret is also exposed, it allows unauthorized parties to obtain an Access Token to make API requests or modify resources.

## How to Fix

[shared B0247]
