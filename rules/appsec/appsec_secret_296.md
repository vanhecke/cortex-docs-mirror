# Azure Communication Services Connection String detected in code
RuleID: APPSEC_SECRET_296
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-296

## Impact

The Azure Communication Services Connection String grants full control over the communication service. Exposure allows an attacker to send unauthorized messages or calls using your identity, leading to billing fraud and reputational damage.

## How to Fix

[shared B0251]
