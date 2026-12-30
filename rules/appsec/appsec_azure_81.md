# Azure App Service Web app does not use latest PHP version misconfiguration detected in code

ID: appsec/appsec_azure_81
Severity: Low
Tags: cortex-cloud, appsec

Azure App Service web applications developed with the PHP should use the latest available version of PHP to ensure the latest security fixes are in use.

## Response

Resource: azurerm_app_service Arguments: php_version - (Optional) The version of PHP to use in this App Service. Possible values are 5.5, 5.6, 7.0, 7.1, 7.2, 7.3 and 7.4. resource "azurerm_app_service" "example" { ... + site_config { + php_version = "7.4" } }
