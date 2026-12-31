# API Management with Public Access misconfiguration detected in code
RuleID: APPSEC_AZURE_174
Sev: MEDIUM
Cat: Public Exposure
Subcat: APIs
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-174

## Impact

Ensure API management public access is disabled

## How to Fix

Resource: azurerm_api_management Arguments: public_network_access_enabled resource "azurerm_api_management" "example" { name = "example-api" location = azurerm_resource_group.example.location resource_group_name = azurerm_resource_group.example.name publisher_name = "My Company" publisher_email = "company@terraform.io" + public_network_access_enabled = false tags = { Environment = "production" } }
