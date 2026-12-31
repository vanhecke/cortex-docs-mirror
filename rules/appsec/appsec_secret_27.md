# Bitbucket Key detected in code
RuleID: APPSEC_SECRET_27
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-27

## Impact

A Bitbucket Key (Client ID/Secret) is used to authenticate programmatic access to Bitbucket Cloud APIs and repositories. Exposure of this secret allows an attacker to tamper with version control, steal proprietary code, or perform unauthorized actions on Bitbucket resources.

## How to Fix

[shared B0250]
