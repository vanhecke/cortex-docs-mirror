# Lacework API Secrets detected in code
RuleID: APPSEC_SECRET_136
Sev: MEDIUM
Cat: API Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-136

## Impact

The Lacework API Secret is the confidential credential used with the KeyID to authenticate API requests to the cloud security platform. Exposure is a Critical Risk as it allows an attacker to impersonate your security application, granting them the ability to read sensitive cloud security and compliance data, disable security policies, or manipulate core security configurations.

## How to Fix

[shared B0248]
