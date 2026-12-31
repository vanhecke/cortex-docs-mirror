# Jenkins API Token detected in code
RuleID: APPSEC_SECRET_268
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-268

## Impact

The Jenkins API Token is generated for programmatic API access to the CI/CD controller. An exposed token can be exploited to achieve Remote Code Execution (RCE) on the controller, extract encrypted secrets, or trigger unauthorized build and deployment processes.

## How to Fix

[shared B0250]
