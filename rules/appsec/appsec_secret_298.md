# Azure Cosmosdb Key Identifiable detected in code
RuleID: APPSEC_SECRET_298
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-298

## Impact

The Azure Cosmosdb Key (master key) grants root-level access to the entire account. Exposure is a Catastrophic Risk, allowing for unauthorized data plane and control plane access, modification, or deletion of all databases/containers.

## How to Fix

[shared B0249]
