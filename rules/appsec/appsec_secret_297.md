# Azure Batch Key Identifiable detected in code
RuleID: APPSEC_SECRET_297
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-297

## Impact

The Azure Batch Key is an authentication key used to manage and access the High-Performance Computing (HPC) service. Exposure grants an attacker control over the Batch account, allowing them to deploy tasks, consume massive compute resources (billing fraud), and access sensitive job and task metadata.

## How to Fix

[shared B0248]
