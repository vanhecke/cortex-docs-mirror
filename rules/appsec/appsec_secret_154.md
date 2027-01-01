# DataDog Token detected in code
RuleID: APPSEC_SECRET_154
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-154

## Impact

The DataDog Token grants access to sensitive performance metrics, application logs, and infrastructure topology. An attacker could read sensitive operational data, flood the platform with fake data, or manipulate monitoring settings.

## How to Fix

[shared B0247]
