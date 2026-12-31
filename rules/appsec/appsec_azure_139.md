# Azure Container registries Public access to All networks is enabled misconfiguration detected in cod
RuleID: APPSEC_AZURE_139
Sev: MEDIUM
Cat: Public Exposure
Subcat: Storage Buckets
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: b16fd635-a38f-4525-a4e0-ae3e01415095
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-139

## Impact

Disabling public network access improves security for your Azure Container Registry (ACRs).

## How to Fix

Resource: azurerm_container_registry Arguments: public_network_access_enabled resource "azurerm_container_registry" "ckv_unittest_pass" { name = "containerRegistry1" resource_group_name = azurerm_resource_group.rg.name location = azurerm_resource_group.rg.location public_network_access_enabled = false }
