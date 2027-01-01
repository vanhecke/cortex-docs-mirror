# SoftLayer Credential detected in code
RuleID: APPSEC_SECRET_15
Sev: LOW
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-15

## Impact

SoftLayer (IBM Cloud) Credentials grant administrative access to legacy infrastructure resources. Exposure of this credential could lead to unauthorized management of virtual servers, networks, and storage, resulting in data breaches, infrastructure takeover, or severe operational disruption.

## How to Fix

[shared B0248]
