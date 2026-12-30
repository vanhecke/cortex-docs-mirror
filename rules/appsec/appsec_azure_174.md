# API Management with Public Access misconfiguration detected in code

ID: appsec/appsec_azure_174
Severity: Medium
Tags: cortex-cloud, appsec

Ensure API management public access is disabled

## Response

Resource: azurerm_api_management Arguments: public_network_access_enabled resource "azurerm_api_management" "example" { name = "example-api" location = azurerm_resource_group.example.location resource_group_name = azurerm_resource_group.example.name publisher_name = "My Company" publisher_email = "company@terraform.io" + public_network_access_enabled = false tags = { Environment = "production" } }
