# NPM Token detected in code
RuleID: APPSEC_SECRET_12
Sev: LOW
Cat: Sensitive Tokens
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-12

## Impact

The NPM Token authenticates the user or system to the NPM registry for operations like publishing, modifying, and deleting packages. Compromise of this token enables an attacker to perform unauthorized package management operations, which could result in malicious code injection into downstream dependencies or complete package takeover.

## How to Fix

[shared B0246]
