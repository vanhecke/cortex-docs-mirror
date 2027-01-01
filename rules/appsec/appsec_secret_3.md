# Azure Storage Account Access Key detected in code
RuleID: APPSEC_SECRET_3
Sev: HIGH
Cat: Cloud Service Provider Keys
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-3

## Impact

An Azure Storage Account Access Key grants full Shared Key authorization to the storage account. Exposure is a Critical Compromise, enabling an attacker to read, write, or delete all data across blobs, queues, and tables, leading to massive data breaches or service disruption.

## How to Fix

[shared B0248]
