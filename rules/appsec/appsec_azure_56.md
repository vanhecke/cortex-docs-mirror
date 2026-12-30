# Azure Function App authentication is off misconfiguration detected in code

ID: appsec/appsec_azure_56
Severity: Low
Tags: cortex-cloud, appsec

Azure App Service Authentication is a feature that can prevent anonymous HTTP requests from reaching the Function app, or authenticate those that have tokens before they reach the Function app.

## Response

Resource: azurerm_function_app Arguments: auth_settings.enabled resource "azurerm_function_app" "example" { ... + auth_settings { + enabled = true } }
