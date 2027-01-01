# Pulumi Access Token detected in code
RuleID: APPSEC_SECRET_60
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-60

## Impact

A Pulumi Access Token provides programmatic access to the Pulumi infrastructure as code platform. Exposure grants an attacker the ability to provision, modify, or delete cloud resources managed by the platform, leading to potential infrastructure compromise and data exfiltration.

## How to Fix

[shared B0248]
