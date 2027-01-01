# Codecov API key detected in code
RuleID: APPSEC_SECRET_30
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-30

## Impact

The Codecov API key grants access to code coverage reports. Exposure allows unauthorized access to coverage data and reports, potentially leading to the exposure of sensitive code information and the misuse of coverage data.

## How to Fix

[shared B0247]
