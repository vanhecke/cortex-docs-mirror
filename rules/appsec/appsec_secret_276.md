# ASPNet Validation Key detected in code
RuleID: APPSEC_SECRET_276
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-276

## Impact

The ASPNet Validation Key is a confidential cryptographic key used for generating the Message Authentication Code (MAC). Exposure is a Critical Risk that exposes the application to ViewState tampering attacks, potentially leading to deserialization attack and Remote Code Execution (RCE).

## How to Fix

[shared B0255]
