# Generic CLI key detected in code
RuleID: APPSEC_SECRET_212
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-212

## Impact

The Generic CLI Key is used for Command Line Interface (CLI) authentication with backend services. Exposure grants an attacker the ability to run administrative commands and maintain persistent access due to long-lived credentials.

## How to Fix

[shared B0247]
