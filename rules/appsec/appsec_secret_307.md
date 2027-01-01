# DigitalOcean OAuth Application Token v1 detected in code
RuleID: APPSEC_SECRET_307
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-307

## Impact

The DigitalOcean OAuth Application Token grants access to resources on behalf of a user. Exposure allows an attacker to impersonate the user and unauthorizedly manage or destroy infrastructure the user has access to.

## How to Fix

[shared B0250]
