# Artifactory Credentials detected in code
RuleID: APPSEC_SECRET_1
Sev: MEDIUM
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-1

## Impact

Artifactory Credentials are used to authenticate and authorize access to your artifact repository, managing proprietary libraries and binary resources. Exposure of this secret grants an attacker unauthorized access to the artifact repository, potentially leading to supply chain compromise, unauthorized publication of malicious artifacts, or theft of intellectual property.

## How to Fix

[shared B0250]
