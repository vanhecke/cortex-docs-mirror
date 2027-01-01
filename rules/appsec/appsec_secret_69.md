# Travis Personal Token detected in code
RuleID: APPSEC_SECRET_69
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-69

## Impact

A Travis Personal Token grants unauthorized access to CI/CD pipelines, exposure of environment variables, and the ability to manipulate build processes. Compromise can lead to unauthorized code execution and the exfiltration of sensitive build configuration data.

## How to Fix

[shared B0246]
