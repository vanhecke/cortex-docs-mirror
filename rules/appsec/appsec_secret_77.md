# MongoDB Connection String detected in code
RuleID: APPSEC_SECRET_77
Sev: LOW
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-77

## Impact

The MongoDB Connection String contains all credentials (URI format). Exposure provides an attacker with unauthorized access to databases, leading to data breaches, unauthorized modifications, and unauthorized data deletion.

## How to Fix

[shared B0253]
