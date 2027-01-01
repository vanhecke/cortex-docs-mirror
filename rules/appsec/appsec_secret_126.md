# Mailjet Keys Secret detected in code
RuleID: APPSEC_SECRET_126
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-126

## Impact

The Mailjet Keys Secret is the confidential component required for full authentication. Exposure is a critical breach that grants unauthorized parties access to the account, enabling them to send spam or phishing campaigns using the organization's identity.

## How to Fix

[shared B0247]
