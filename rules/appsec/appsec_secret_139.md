# Zoom API JWT Secrets detected in code
RuleID: APPSEC_SECRET_139
Sev: LOW
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-139

## Impact

The Zoom API JWT Secrets component is used to sign the payload of a JWT. Leakage is a critical vulnerability allowing an attacker to generate tokens with administrator permissions, leading to security breaches, data leaks, and unauthorized manipulation of meetings and user accounts.

## How to Fix

[shared B0251]
