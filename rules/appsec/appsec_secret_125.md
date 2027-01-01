# Mailjet Keys ID detected in code
RuleID: APPSEC_SECRET_125
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-125

## Impact

The Mailjet Keys ID is the API Key component acting as the unique identifier. Exposure, especially when paired with the Secret, enables a security breach, giving unauthorized access and the ability to send fraudulent emails.

## How to Fix

[shared B0247]
