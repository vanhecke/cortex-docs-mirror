# CORS allows resource to access app services misconfiguration detected in code
RuleID: APPSEC_AZURE_57
Sev: LOW
Cat: Public Exposure
Subcat: APIs
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-azure-57

## Impact

Cross-Origin Resource Sharing (CORS) should not allow all domains to access your web application. Allow only required domains to interact with your web app.

## How to Fix

Resource: azurerm_app_service Arguments: cors resource "azurerm_app_service" "example" { ... site_config { + cors { + allowed_origins = ["192.0.0.1"] + } }
