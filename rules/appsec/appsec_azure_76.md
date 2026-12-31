# Azure Batch account does not use key vault to encrypt data misconfiguration detected in code
RuleID: APPSEC_AZURE_76
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-azure-76

## Impact

Use customer-managed keys to manage the encryption at rest of your Batch account data. By default, customer data is encrypted with service-managed keys, but customer-managed keys are commonly required to meet regulatory compliance standards. Customer-managed keys enable the data to be encrypted with an Azure Key Vault key created and owned by you. You have full control and responsibility for the key lifecycle, including rotation and management.

## How to Fix

Resource: azurerm_batch_account Arguments: key_vault_reference resource "azurerm_batch_account" "example" { ... + key_vault_reference { id = "test" url = "https://test.com" } }
