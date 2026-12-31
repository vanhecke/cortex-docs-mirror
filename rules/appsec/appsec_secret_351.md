# ASP.NET Decryption Key detected in code
RuleID: APPSEC_SECRET_351
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-351

## Impact

The ASP.NET Decryption Key (MachineKey) protects ViewState and Forms Authentication. Exposure is a Critical Risk allowing an attacker to tamper with the ViewState to perform Cross-Site Scripting (XSS) or decrypt authentication tickets to hijack user sessions.

## How to Fix

[shared B0254]
