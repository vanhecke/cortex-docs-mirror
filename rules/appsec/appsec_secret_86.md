# SonarQube Token detected in code
RuleID: APPSEC_SECRET_86
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-86

## Impact

The SonarQube Token grants access to code analysis data. Exposure can lead to unauthorized access to code analysis results, exposure of sensitive code information, and possible manipulation of code quality metrics.

## How to Fix

[shared B0247]
