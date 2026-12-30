# CORS allows resource to access app services misconfiguration detected in code

ID: appsec/appsec_azure_57
Severity: Low
Tags: cortex-cloud, appsec

Cross-Origin Resource Sharing (CORS) should not allow all domains to access your web application. Allow only required domains to interact with your web app.

## Response

Resource: azurerm_app_service Arguments: cors resource "azurerm_app_service" "example" { ... site_config { + cors { + allowed_origins = ["192.0.0.1"] + } }
