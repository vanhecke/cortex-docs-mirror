# WeChat App User ID detected in code
RuleID: APPSEC_SECRET_131
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-131

## Impact

The WeChat App User ID is the public Client ID. When coupled with the App Key Secret, it allows an attacker to gain unauthorized access to the account and associated data, leading to data breaches and potential financial loss from fraudulent activities.

## How to Fix

[shared B0254]
