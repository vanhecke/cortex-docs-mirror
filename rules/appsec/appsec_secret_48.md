# Heroku Platform Key detected in code
RuleID: APPSEC_SECRET_48
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-48

## Impact

The Heroku Platform Key provides authentication for managing applications, Dynos, and configuration. Exposure allows an attacker to unauthorizedly modify application code, change configurations (e.g., environment variables), or manipulate application scaling, leading to application takeover or data theft.

## How to Fix

[shared B0252]
