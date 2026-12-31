# Azure Functions App Key Header detected in code
RuleID: APPSEC_SECRET_266
Sev: HIGH
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-266

## Impact

The Azure Functions App Key (Header) secures access to a specific Function endpoint when passed via the HTTP Authorization Header. Exposure allows unauthorized requests to be processed, leading to misuse of the function's logic, unauthorized access to linked data or resources, and potential escalation of privileges.

## How to Fix

[shared B0252]
