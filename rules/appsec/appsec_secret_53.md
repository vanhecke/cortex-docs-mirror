# Netlify Token detected in code
RuleID: APPSEC_SECRET_53
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-53

## Impact

The Netlify Token grants access to the web hosting/deployment platform. Exposure allows an attacker to unauthorizedly deploy web applications, modify deployment configurations, or exfiltrate sensitive environment variables.

## How to Fix

[shared B0247]
