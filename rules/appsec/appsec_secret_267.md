# Azure Functions App Key Query Parameter detected in code
RuleID: APPSEC_SECRET_267
Sev: HIGH
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-267

## Impact

The Azure Functions App Key (Query Parameter) secures access to a specific Function endpoint when passed in the request URL. Exposure allows unauthorized requests to be processed, carrying the highest risk of accidental logging (browser history, server logs) leading to misuse of the function's logic and data access.

## How to Fix

[shared B0252]
