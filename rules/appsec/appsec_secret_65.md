# Sentry Token detected in code
RuleID: APPSEC_SECRET_65
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-65

## Impact

The Sentry Authentication Token grants access to error tracking and monitoring data. Exposure allows unauthorized access to application logging and error reporting, potentially revealing sensitive debugging information.

## How to Fix

[shared B0251]
