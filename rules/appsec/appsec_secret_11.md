# Mailchimp Access Key detected in code
RuleID: APPSEC_SECRET_11
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-11

## Impact

The Mailchimp Access Key grants programmatic control over email campaigns and subscriber lists. Exposure is a Critical Risk allowing an attacker to exfiltrate subscriber data, send unauthorized emails, or manipulate account and campaign settings.

## How to Fix

[shared B0247]
