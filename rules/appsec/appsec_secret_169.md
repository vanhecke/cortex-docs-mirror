# Azure Service Management Certificate detected in code
RuleID: APPSEC_SECRET_169
Sev: HIGH
Cat: Encryption Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-169

## Impact

An Azure Service Management Certificate is an X.509 certificate used for authentication and management tasks across Azure services. Exposure of an unprotected certificate is a Critical Vulnerability, enabling an attacker to gain unauthorized, high-privilege management access to a wide array of Azure resources, leading to mass infrastructure compromise.

## How to Fix

[shared B0248]
