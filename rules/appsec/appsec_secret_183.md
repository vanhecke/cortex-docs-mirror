# SMTP credentials - Secret detected in code
RuleID: APPSEC_SECRET_183
Sev: MEDIUM
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-183

## Impact

The SMTP credentials Secret (User ID/Token) is a component of the authentication pair. Combined with the password, it allows an attacker to authenticate independently and utilize the organization's email infrastructure for malicious activities.

## How to Fix

[shared B0249]
