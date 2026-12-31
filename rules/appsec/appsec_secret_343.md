# Azure Logic App Shared Access Signature detected in code
RuleID: APPSEC_SECRET_343
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-343

## Impact

The Azure Logic App Shared Access Signature (SAS) is a URI-based token. Exposure is a High Risk allowing anyone with the link to trigger serverless workflows (HTTP triggers) without further authentication, potentially abusing business logic or incurring execution costs.

## How to Fix

[shared B0252]
