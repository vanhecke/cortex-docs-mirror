# App Configuration Public Access Enabled misconfiguration detected in code
RuleID: APPSEC_AZURE_185
Sev: HIGH
Cat: Public Exposure
Subcat: APIs
FW: Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-185

## Impact

Ensure 'Public Access' is not Enabled for App configuration

## How to Fix

Resource: azurerm_app_configuration Arguments: public_network_access resource "azurerm_app_configuration" "example" { name = "example-app-configuration" location = azurerm_resource_group.example.location resource_group_name = azurerm_resource_group.example.name # ... other configurations ... + public_network_access = "Disabled" // Ensure public access is disabled }
