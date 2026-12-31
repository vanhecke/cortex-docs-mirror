# App services do not use Azure files misconfiguration detected in code
RuleID: APPSEC_AZURE_88
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-azure-88

## Impact

The content directory of an app service should be located on an Azure file share. The storage account information for the file share must be provided before any publishing activity.

## How to Fix

Resource: azurerm_app_service Arguments: storage_account.type resource "azurerm_app_service" "example" { ... + storage_account { name = "test_name" + type = "AzureFiles" ... } }
