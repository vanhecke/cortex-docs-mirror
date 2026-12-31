# Azure Data Explorer cluster disk encryption is disabled misconfiguration detected in code
RuleID: APPSEC_AZURE_74
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: 4894f56b-6d71-40c9-82f9-660266a23439
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-azure-74

## Impact

Enabling encryption at rest using a customer-managed key on your Azure Data Explorer cluster provides additional control over the key being used by the encryption at rest. This feature is often applicable to customers with special compliance requirements and requires a Key Vault to managing the keys.

## How to Fix

Resource: azurerm_kusto_cluster Arguments: enable_disk_encryption resource "azurerm_kusto_cluster" "example" { ... + enable_disk_encryption = true }
