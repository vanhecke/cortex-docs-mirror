# PlanetScale Token detected in code
RuleID: APPSEC_SECRET_58
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-58

## Impact

The PlanetScale Token grants programmatic access to database operations. Exposure can lead to data breaches and unauthorized database operations against the managed database platform.

## How to Fix

[shared B0247]
