# Keycloak API key detected in code
RuleID: APPSEC_SECRET_203
Sev: HIGH
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-203

## Impact

The Keycloak API key grants access to the centralized Identity and Access Management (IAM) system. Exposure allows an attacker to create, modify, or delete users, clients, and realms, leading to a widespread authentication bypass and account takeover.

## How to Fix

[shared B0251]
