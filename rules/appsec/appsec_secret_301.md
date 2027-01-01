# Azure Search Admin Key detected in code
RuleID: APPSEC_SECRET_301
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-301

## Impact

The Azure Search Admin Key grants full administrative control over the search index, data sources, and indexers. Exposure allows an attacker to access, modify, or delete the indexed data.

## How to Fix

[shared B0249]
