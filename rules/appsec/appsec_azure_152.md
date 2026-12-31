# Azure Client Certificates are not enforced for API management misconfiguration detected in code
RuleID: APPSEC_AZURE_152
Sev: LOW
Cat: Public Exposure
Subcat: APIs
FW: Terraform
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-152

## Impact

By enforcing client certificates for API management, you can ensure that only clients that have a valid certificate are able to access your APIs. This can help prevent unauthorized access to your APIs, and can also help protect against potential security threats such as data breaches or denial of service attacks.

## How to Fix

Resource: azurerm_app_service Arguments: client_cert_enabled resource "azurerm_app_service" "pass" { name = "example-app-service" location = azurerm_resource_group.example.location resource_group_name = azurerm_resource_group.example.name app_service_plan_id = azurerm_app_service_plan.example.id client_cert_enabled = true }
