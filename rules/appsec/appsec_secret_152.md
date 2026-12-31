# Coveralls Token detected in code
RuleID: APPSEC_SECRET_152
Sev: MEDIUM
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-152

## Impact

The Coveralls Token is used to authenticate code coverage data uploads. Exposure allows an attacker to upload fake or manipulated code coverage reports, which can undermine development quality gates and hide actual regressions in test coverage.

## How to Fix

[shared B0251]
