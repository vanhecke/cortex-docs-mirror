# Azure Event Grid Topic Public Network Access misconfiguration detected in code
RuleID: APPSEC_AZURE_193
Sev: MEDIUM
Cat: Public Exposure
Subcat: APIs
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-193

## Impact

Ensure public network access is disabled for Azure Event Grid Topic

## How to Fix

Resource: azurerm_eventgrid_topic Arguments: public_network_access_enabled resource "azurerm_eventgrid_topic" "example" { name = "example-topic" location = azurerm_resource_group.example.location resource_group_name = azurerm_resource_group.example.name # ... other configurations ... + public_network_access_enabled = false # ... other configurations ... }
