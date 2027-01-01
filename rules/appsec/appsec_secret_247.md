# Kubernetes Docker secret detected in code
RuleID: APPSEC_SECRET_247
Sev: LOW
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-247

## Impact

A Kubernetes Docker Secret stores authentication credentials for accessing private container registries. Exposure of these credentials compromises the image supply chain, allowing an attacker to pull proprietary container images (IP theft) or potentially push malicious, backdoored images into your build pipeline.

## How to Fix

[shared B0248]
