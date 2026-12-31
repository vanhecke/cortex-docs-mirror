# Samsara API token detected in code
RuleID: APPSEC_SECRET_263
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-263

## Impact

The Samsara API Token grants programmatic access to IoT and fleet management solutions. Exposure allows an attacker to gain unauthorized access to sensitive data, such as vehicle location, driver information, or manipulate operational workflows.

## How to Fix

[shared B0251]
