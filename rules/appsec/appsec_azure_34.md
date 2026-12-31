# Azure storage account has a blob container that is publicly accessible misconfiguration detected in
RuleID: APPSEC_AZURE_34
Sev: HIGH
Cat: Public Exposure
Subcat: Storage Buckets
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-34

## Impact

Ensure that 'Public access level' is set to Private for blob containers

## How to Fix

Resource: azurerm_storage_container Arguments: container_access_type resource "azurerm_storage_container" "example" { ... + container_access_type = "private" }
