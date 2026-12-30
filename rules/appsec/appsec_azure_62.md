# CORS allows resources to access function apps misconfiguration detected in code

ID: appsec/appsec_azure_62
Severity: Low
Tags: cortex-cloud, appsec

Cross-Origin Resource Sharing (CORS) should not allow all domains to access your Function app. Allow only required domains to interact with your Function app.

## Response

Resource: azurerm_function_app Arguments: site_config.cors resource "azurerm_function_app" "example" { ... site_config { + cors { + allowed_origins = ["192.0.0.1"] } } }
