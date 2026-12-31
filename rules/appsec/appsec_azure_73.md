# Azure Automation account variables are not encrypted misconfiguration detected in code
RuleID: APPSEC_AZURE_73
Sev: LOW
Cat: Storage
Subcat: Encryption
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: 9f439679-edfa-482f-8627-bf1d00ebbe7e
Tags: cortex-cloud; appsec
src: iac-security/storage/appsec-azure-73

## Impact

If you have Automation Account Variables storing sensitive data that are not already encrypted, then you will need to delete them and recreate them as encrypted variables.

## How to Fix

Resource: azurerm_automation_variable_int Arguments: encrypted resource "azurerm_automation_variable_int" "example" { ... + encrypted = true }
