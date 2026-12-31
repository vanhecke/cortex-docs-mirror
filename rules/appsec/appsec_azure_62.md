# CORS allows resources to access function apps misconfiguration detected in code
RuleID: APPSEC_AZURE_62
Sev: LOW
Cat: Public Exposure
Subcat: APIs
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
Tags: cortex-cloud; appsec
src: iac-security/networking/appsec-azure-62

## Impact

Cross-Origin Resource Sharing (CORS) should not allow all domains to access your Function app. Allow only required domains to interact with your Function app.

## How to Fix

Resource: azurerm_function_app Arguments: site_config.cors resource "azurerm_function_app" "example" { ... site_config { + cors { + allowed_origins = ["192.0.0.1"] } } }
