# Azure Function App authentication is off misconfiguration detected in code
RuleID: APPSEC_AZURE_56
Sev: LOW
Cat: Public Exposure
Subcat: APIs
FW: ARM, Bicep, Terraform, Terraform Plan
Prov: AZURE
MappedRule: b363fa7f-b967-4f99-9194-8ff0730372f6
Tags: cortex-cloud; appsec
src: iac-security/iam/appsec-azure-56

## Impact

Azure App Service Authentication is a feature that can prevent anonymous HTTP requests from reaching the Function app, or authenticate those that have tokens before they reach the Function app.

## How to Fix

Resource: azurerm_function_app Arguments: auth_settings.enabled resource "azurerm_function_app" "example" { ... + auth_settings { + enabled = true } }
