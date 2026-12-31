# Azure Data Explorer cluster double encryption is disabled misconfiguration detected in code
RuleID: APPSEC_AZURE_75
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: c55bf782-ea80-44f0-becc-7b50df873d8a
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-azure-75

## Impact

Enabling double encryption helps protect and safeguard your data to meet your organizational security and compliance commitments. When double encryption has been enabled, data in the storage account is encrypted twice, once at the service level and once at the infrastructure level, using two different encryption algorithms and two different keys.

## How to Fix

Resource: azurerm_kusto_cluster Arguments: double_encryption_enabled resource "azurerm_kusto_cluster" "example" { ... + double_encryption_enabled = true }
