# DigitalOcean Refresh Token v1 detected in code
RuleID: APPSEC_SECRET_309
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-309

## Impact

The DigitalOcean Refresh Token is used to renew access tokens. Exposure grants an attacker continuous, persistent access to manage the user's DigitalOcean infrastructure, resulting in long-term operational disruption and financial abuse.

## How to Fix

[shared B0250]
