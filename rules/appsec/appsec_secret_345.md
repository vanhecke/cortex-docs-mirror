# Laravel App Key detected in code
RuleID: APPSEC_SECRET_345
Sev: LOW
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-345

## Impact

The Laravel App Key (APP_KEY) is the master cryptographic key for the framework. Exposure is a Critical Risk allowing an attacker to decrypt session cookies, forge session identities (login as any user), or exploit deserialization vulnerabilities to achieve Remote Code Execution (RCE).

## How to Fix

[shared B0254]
