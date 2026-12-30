# Azure App Service Web app does not use latest Python version misconfiguration detected in code

ID: appsec/appsec_azure_82
Severity: Low
Tags: cortex-cloud, appsec

Azure App Service web applications developed with the Python should use the latest available version of Python to ensure the latest security fixes are in use.

## Response

Resource: azurerm_app_service Arguments: python_version - (Optional) The version of Python to use in this App Service. Possible values are 2.7 and 3.4. resource "azurerm_app_service" "example" { ... + site_config { + python_version = "3.4" } ", }
