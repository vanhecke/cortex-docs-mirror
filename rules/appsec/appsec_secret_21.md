# Airtable API Key detected in code
RuleID: APPSEC_SECRET_21
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-21

## Impact

The Airtable API Key grants access to create, fetch, update, and delete records across databases. Exposure allows an attacker to exfiltrate or manipulate large volumes of structured data, leading to data breaches or data integrity issues.

## How to Fix

[shared B0251]
