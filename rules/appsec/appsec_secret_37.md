# DroneCI Token detected in code
RuleID: APPSEC_SECRET_37
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-37

## Impact

The DroneCI Token is used to authorize requests and grant access to the CI/CD service API. A compromised token can lead to unauthorized execution of build jobs, exposure of repository credentials, and potential manipulation of deployment processes.

## How to Fix

[shared B0246]
