# Azure App Service web apps with public network access misconfiguration detected in code
RuleID: APPSEC_AZURE_222
Sev: MEDIUM
Cat: Public Exposure
Subcat: APIs
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: 6db58a3a-760a-4cf6-bb3e-b807f6e41bfc
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-222

## Impact

Azure Web Apps are a fully managed platform for building, deploying, and scaling web apps. They can be configured to allow public access over the internet or restricted access through Virtual Networks and VPNs. This rule checks whether public network access to Azure Web Apps is disabled.

## How to Fix

Resource: azurerm_linux_web_app azurerm_windows_web_app Arguments: public_network_access_enabled resource "azurerm_linux_web_app" "example" { name = "example-app" resource_group_name = azurerm_resource_group.example.name location = azurerm_resource_group.example.location # ... other configurations ... + public_network_access_enabled = false } resource "azurerm_windows_web_app" "example" { name = "example-app" resource_group_name = azurerm_resource_group.example.name location = azurerm_resource_group.example.location # ... other configurations ... + public_network_access_enabled = false }
